# JOBY Hub Lua 自定义卡片插件显示协议文档

[English](lua-plugin-card-protocol.md) · **简体中文**

- **适用版本**：JOBY Hub Lua 插件宿主 v2
- **底层硬件协议**：DD05 `0x25 SET_DASHBOARD`
- **适用对象**：自定义卡片插件开发者、AI 辅助插件生成（配套开发 Skill 见 [SKILL.zh-CN.md](../SKILL.zh-CN.md) / [SKILL.md](../SKILL.md)）

---

## 1. 协议核心原则

1. **纯数据契约，不负责绘制**：插件 `main.lua` 只采集并计算业务数据，返回一个 Lua Table（最终序列化为 JSON 对象），由 JOBY Hub 宿主完成字段投影、协议校验与 `0x25 SET_DASHBOARD` 差量下发，由 DD05 固件负责屏幕排版绘制。
2. **宿主所有权字段（禁止覆写）**：以下 6 个字段由工作台布局与清单决定，**脚本返回值绝对不能包含**，否则宿主直接以 `schema` 阶段报错拒绝：
   - `Col`、`Row`、`ColSpan`、`RowSpan`、`Title`、`Type`
3. **严格模式校验**：
   - 拒绝所有未定义字段、重复字段与显式 `null` 字段；
   - 所有文本长度上限均按 **UTF-8 字节数** 计算（1 个常用汉字占 3 字节）；
   - 单页所有卡片总 JSON 负载上限 **8192 字节**；
   - `Color` 仅接受标准 6 位十六进制 `#RRGGBB`（例如 `#16A34A`、`#E0312B`）。

---

## 2. 卡片上下文（只读全局表 `context`）

当用户将自定义版式卡片拖入信息工作台并绑定插件后，宿主在每次后台调度执行与 Dry-run 试运行时，都会向 Lua 沙箱注入只读全局表 **`context`**，让同一插件能够感知当前工作台、卡片尺寸与位置并自适应输出内容：

```lua
-- 只读全局表 context 结构示例
context = {
  deviceSerial = "D0D36I024U3670001", -- 当前绑定的 DD05 设备序列号（未绑定设备试运行时为空字符串）
  pageId       = "dashboard_1",       -- 所在信息工作台：dashboard_1 | dashboard_2 | dashboard_3
  cardId       = "card-1733660000",   -- 卡片唯一 ID
  templateId   = "custom-2x1",        -- 自定义版式模板 ID（custom-1x1 ~ custom-3x2）
  title        = "飞书销售数据变动",   -- 用户在网页控制台设置的卡片标题
  col          = 0,                   -- 左上角列号（0..2）
  row          = 0,                   -- 左上角行号（0..1）
  colSpan      = 2,                   -- 占列数（1..3）
  rowSpan      = 1,                   -- 占行数（1..2）
  size         = "2x1",               -- 便捷尺寸字符串（"1x1"|"1x2"|"2x1"|"2x2"|"3x1"|"3x2"）
}
```

### 尺寸自适应建议
- `1x1`：空间最紧凑，建议 `METRIC` 简短数值（≤ 6 字符）或 `LIST` 最多 2～3 项短文本；
- `2x1` / `1x2`：可展示带 `Caption` / `Percent` 的指标、3～4 项列表或 6～10 点折线/柱状图；
- `2x2` / `3x1` / `3x2`：可展示最多 8 项 `LIST`、最多 16 点 `CHART` 或多行 `TEXT`（≤ 128 字节）。

---

## 2.5 卡片按压回调事件（只读全局表 `event`，来自 `0x42 DASHBOARD_ACTION`）

当用户在 DD05 硬件屏幕上单击某张已绑定插件的卡片时，设备上报 `0x42 DASHBOARD_ACTION`（`{ "PageID", "CellIndex" }`，其中 `CellIndex` 为最近一次 `0x25` 下发的 `Cells` 数组下标 `0..5`，**而非固定六格编号**）。宿主会将其路由到对应已安装插件并立即触发一次执行，同时向 Lua 沙箱注入只读全局表 **`event`**（定时后台刷新时 `event` 为 `nil`）：

```lua
-- 仅在 0x42 按压回调（或 Dry-run 携带 action）时非 nil
event = {
  type      = "press",       -- 交互类型：当前固定为 "press"
  pageId    = "dashboard_1", -- 所在工作台页面
  cellIndex = 0,             -- 0x42 上报的 Cells 数组下标（0..5）
}
```

插件可在收到 `event and event.type == "press"` 时结合 `storage` 切换状态（例如轮换图表样式、翻页或调用接口），并返回新的卡片内容，宿主会自动落盘 `storage` 并立即差量下发更新后的 `0x25` 画面。

---

## 3. 五类卡片显示协议详解

插件在 `manifest.json` 中通过 `dataType`（以及 `chart` 时的 `chartType`）声明输出类型，宿主据此注入协议 `Type`（和 `Style`）并对脚本返回值做严格校验。

### 3.1 数值卡：`dataType: "metric"` → 协议 `METRIC`

适合展示单个核心数字指标及辅助说明。

| 字段 | 类型 | 必填 | 约束与规则 |
| :--- | :--- | :--- | :--- |
| `Value` | `string` | **是** | 1～32 字节（UTF-8），展开后 **≤ 12 字符**，普通字符仅限 `0-9 . , % : + - /` 与空格（支持 `{DAYS}` 等内置占位符） |
| `Unit` | `string` | 否 | 0～16 字节，单行文本 |
| `Caption` | `string` | 否 | 1～64 字节，不允许控制字符；**与 `Percent` 互斥** |
| `TargetDate` | `string` | 否 | 公历 `YYYY-MM-DD`；当 `Value` 或 `Caption` 使用 `{DAYS}` 倒计时占位符时**必填** |

> 注意：纯 `metric` 卡不携带 `Percent` 时**不允许**返回 `Color` 字段（固件规定 `METRIC` 仅在携带 `Percent` 时允许 `Color`）。

**示例（`main.lua`）**：
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
local caption = ctx.colSpan >= 2 and "较昨日 +12.4% · 实时" or "+12.4%"
return {
  Value = "128.4",
  Unit = "万元",
  Caption = caption,
}
```

---

### 3.2 进度卡：`dataType: "progress"` → 协议 `METRIC`（带进度条）

在 `METRIC` 基础上强制携带进度条百分比。

| 字段 | 类型 | 必填 | 约束与规则 |
| :--- | :--- | :--- | :--- |
| `Value` | `string` | **是** | 1～32 字节，展开后 ≤ 12 字符 |
| `Percent` | `integer` | **是** | `0..=100`；**不可同时返回 `Caption`** |
| `Unit` | `string` | 否 | 0～16 字节，单行文本 |
| `Color` | `string` | 否 | `#RRGGBB` 进度条颜色（默认 `#E0312B`） |

**示例（`main.lua`）**：
```lua
return {
  Value = "78",
  Unit = "%",
  Percent = 78,
  Color = "#16A34A",
}
```

---

### 3.3 列表卡：`dataType: "list"` → 协议 `LIST`

适合展示多条清单、待办勾选或分项进度。

| 字段 | 类型 | 必填 | 约束与规则 |
| :--- | :--- | :--- | :--- |
| `Items` | `array<ListItem>` | **是** | `0..=8` 项 |

每个 `ListItem` 仅允许以下 4 个字段：

| 字段 | 类型 | 必填 | 约束与规则 |
| :--- | :--- | :--- | :--- |
| `Text` | `string` | **是** | 1～48 字节（UTF-8），**不允许换行**（`\r`/`\n`） |
| `Done` | `boolean` | 否 | 待办勾选态；**与 `Percent` 互斥** |
| `Percent` | `integer` | 否 | `0..=100` 单项进度条；**与 `Done` 互斥** |
| `Color` | `string` | 否 | `#RRGGBB`；**仅在携带 `Percent` 时允许** |

**示例（`main.lua`）**：
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
local limit = ctx.rowSpan >= 2 and 6 or 3
local items = {}
for i = 1, limit do
  items[i] = { Text = "SKU-" .. i .. " 余量充足", Percent = 80 - i * 5, Color = "#2563EB" }
end
return { Items = items }
```

---

### 3.4 文字卡：`dataType: "text"` → 协议 `TEXT`

适合展示多行摘要、公告、提醒文案。

| 字段 | 类型 | 必填 | 约束与规则 |
| :--- | :--- | :--- | :--- |
| `Text` | `string` | **是** | 1～128 字节（UTF-8），允许 `\n` 换行 |
| `Style` | `string` | 否 | `"NORMAL"`（默认）\| `"LARGE"` \| `"HUGE"` |

> 注意：`TEXT` 卡片**不支持 `Color` 字段**。

**示例（`main.lua`）**：
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
return {
  Text = "今日值班：张三\n备份值班：李四",
  Style = ctx.size == "1x1" and "NORMAL" or "LARGE",
}
```

---

### 3.5 图表卡：`dataType: "chart"` → 协议 `CHART`

在 `manifest.json` 中通过 `"chartType"` 指定样式（`"line"` / `"area"` / `"bar"` / `"ring"`），宿主自动注入 `Style` 字段。

| 字段 | 类型 | 适用 `chartType` | 约束与规则 |
| :--- | :--- | :--- | :--- |
| `Points` | `array<integer>` | `line` / `area` / `bar` **必填**；`ring` **禁止** | `line`/`area` 需 **2～16** 个整数，`bar` 需 **1～16** 个整数，取值范围 `-1_000_000_000..=1_000_000_000` |
| `Percent` | `integer` | `ring` **必填**；`line`/`area`/`bar` **禁止** | `0..=100` |
| `Value` | `string` | 全部可选 | 展开后 ≤ 12 字符（图表主数值标注） |
| `Unit` | `string` | 全部可选 | 0～16 字节 |
| `Color` | `string` | 全部可选 | `#RRGGBB` 图表主色 |

**示例 1（折线图 `chartType: "line"`）**：
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
local count = ctx.colSpan >= 2 and 12 or 6
local pts = {}
for i = 1, count do pts[i] = 100 - i * 6 end
return {
  Points = pts,
  Value = "28",
  Unit = "项",
  Color = "#2563EB",
}
```

**示例 2（环形图 `chartType: "ring"`）**：
```lua
return {
  Percent = 92,
  Value = "92%",
  Color = "#16A34A",
}
```

---

## 4. 常见校验错误速查（`error.stage == "schema"`）

| 常见原因 | 正确做法 |
| :--- | :--- |
| 返回值包含 `Title` / `Col` / `Type` 等字段 | 移除这些字段，由宿主根据工作台布局与清单自动填充 |
| `metric` 卡同时返回了 `Caption` 和 `Percent` | 二选一；进度卡请将清单 `dataType` 设为 `"progress"` 并只返回 `Percent` |
| `metric` 或 `list` 项无 `Percent` 却返回 `Color` | 仅携带 `Percent` 时才附带 `#RRGGBB` 格式 `Color` |
| 中文文本字节超限（如 `Items[].Text` > 48B） | 按 UTF-8 字节数截断（约 16 个汉字），勿直接按字符数估算 |
| `chartType: "line"` 只返回了 1 个点或浮点数 | `Points` 必须为整数数组，`line`/`area` 至少 2 个点，`bar` 至少 1 个点 |
