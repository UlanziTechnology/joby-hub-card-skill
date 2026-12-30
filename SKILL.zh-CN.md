---
name: joby-hub-card-skill
description: 为 JOBY Hub 与 DD05 信息工作台开发、校验、打包（.zip）和试运行自定义卡片 Lua 插件，遵循 Lua 5.4 沙箱 v2 与 0x25 SET_DASHBOARD 显示协议。
---

# JOBY Hub Lua Plugin Skill · 宿主 v2 / DD05 0x25

[English](SKILL.md) · **简体中文**

当用户要求为 **JOBY Hub / DD05 信息工作台** 开发一个自定义卡片 Lua 插件时，请严格遵循本 Skill 完成设计、编码、校验、打包（`.zip`）与导入试运行闭环。

## 在线协议与仓库链接

- **卡片显示协议（`0x25 SET_DASHBOARD`）**：[references/lua-plugin-card-protocol.zh-CN.md](https://github.com/UlanziTechnology/joby-hub-card-skill/blob/main/references/lua-plugin-card-protocol.zh-CN.md)（[English](https://github.com/UlanziTechnology/joby-hub-card-skill/blob/main/references/lua-plugin-card-protocol.md)）
- **Skill 仓库主页**：https://github.com/UlanziTechnology/joby-hub-card-skill
- **本 Skill 原文链接**：https://github.com/UlanziTechnology/joby-hub-card-skill/blob/main/SKILL.zh-CN.md

---

## 1. 工作流（开发 → 打包 → 导入 → 试运行）

1. **先确认需求与边界**：
   - 明确**数据来源**（优先使用免 Key 公开 HTTPS API；需要凭据的放在 `scope: "global"` + `type: "secret"`；内网服务需声明 `permissions.local_network`）。
   - 明确**展示类型**（`metric` / `progress` / `list` / `text` / `chart`）与**卡片级可切换配置**（`config_schema` 中 `scope: "card"` 的参数，便于用户在配置区即时切换样式/口径）。
2. **按标准目录结构生成文件**：
   ```text
   <plugin-id>/
   ├── manifest.json   # 必需，UTF-8 JSON，≤ 32 KiB
   ├── main.lua        # 必需，Lua 5.4 脚本，≤ 32 KiB
   └── icon.svg        # 可选，SVG/PNG 图标，≤ 64 KiB
   ```
   - `id` 仅允许 `[a-zA-Z0-9._-]` 且不能以 `.` 开头，必须与目录名完全一致。
3. **打包为可导入的 `.zip`**：
   ```bash
   zip -r <plugin-id>.zip <plugin-id>/manifest.json <plugin-id>/main.lua <plugin-id>/icon.svg
   ```
   （压缩包 ≤ 512 KiB，解压后 ≤ 1 MiB，最多 16 个文件，禁止软链接与 `..` 路径穿越。）
4. **导入到 JOBY Hub 并试运行**：
   - **方式 A（Web Hub）**：打开 `https://vibebar.ulanzistudio.com/` → 信息工作台 → 「添加卡片 → 自定义（开源 DIY）」→「管理插件」→ 点击「导入 `.zip`」上传 `<plugin-id>.zip` → 点击「试运行」查看实时卡片预览与日志。
   - **方式 B（本机 HTTP API，适合 AI 代理自动验证）**：JOBY Hub 本地服务监听 `127.0.0.1:37861`（端口区间 `37861–37865`）：
     ```bash
     # 导入新插件（或覆盖更新同 id 插件）
     NO_PROXY=127.0.0.1 curl -sS -X POST \
       -H "Content-Type: application/zip" \
       --data-binary "@<plugin-id>.zip" \
       http://127.0.0.1:37861/api/workbench/plugins/import

     # Dry-run 试运行（可传草稿参数与模拟卡片尺寸）
     NO_PROXY=127.0.0.1 curl -sS -X POST \
       -H "Content-Type: application/json" \
       -d '{"cardSettings":{},"context":{"colSpan":2,"rowSpan":1}}' \
       http://127.0.0.1:37861/api/workbench/plugins/<plugin-id>/test
     ```

---

## 2. `manifest.json` 规范（`"schema_version": 2`）

```json
{
  "schema_version": 2,
  "id": "my-custom-card",
  "version": "1.0.0",
  "name": "卡片显示名称（≤ 64B）",
  "description": "一句话说明用途（≤ 256B）",
  "author": "Your Name",
  "icon": "icon.svg",
  "dataType": "chart",
  "chartType": null,
  "refresh_seconds": 300,
  "permissions": {
    "allowed_domains": ["api.example.com"],
    "local_network": {
      "enabled": false,
      "hosts": [],
      "allow_http": false,
      "allowed_ports": []
    }
  },
  "config_schema": [
    {
      "key": "api_token",
      "label": "访问令牌",
      "type": "secret",
      "scope": "global",
      "required": false,
      "description": "由 JOBY Hub 本机加密保存，绝不回传前端或导出"
    },
    {
      "key": "style_mode",
      "label": "显示样式",
      "type": "select",
      "scope": "card",
      "default": "AREA",
      "options": [
        { "label": "面积图", "value": "AREA" },
        { "label": "折线图", "value": "LINE" },
        { "label": "柱状图", "value": "BAR" }
      ]
    }
  ],
  "actions": {
    "press": {
      "type": "open_url",
      "url": "https://example.com/"
    }
  }
}
```

### 清单硬约束
- `dataType` 仅限：`"metric"` | `"progress"` | `"list"` | `"text"` | `"chart"`。
- 当 `dataType` 为 `"chart"` 时：
  - 若固定样式，设置 `"chartType": "line" | "area" | "bar" | "ring"`；
  - 若希望在卡片配置区动态切换 `LINE` / `AREA` / `BAR`，省略 `"chartType"`（或设为 `null`），由 `main.lua` 返回 `Style = "LINE" | "AREA" | "BAR"`。
- `refresh_seconds`：`5..=86400`。
- `config_schema` 最多 32 项，支持 5 种 `type`：`string`、`number`、`boolean`、`select`（需非空 `options`）、`secret`（**强制 `scope: "global"` 且不能声明 `default`**）。
- `permissions.allowed_domains`：仅填纯域名（如 `"api.npmjs.org"`），不含协议、端口或通配符 `*`。
- `actions.press`（推荐，兼容旧版 `openAction`）：支持 `open_url`（`url`）、`open_app`（`app_name`）、`device_page`（`page`: `schedule` | `clock` | `reminders`）、`script`（仅走 Lua `event` 回调）与 `none`。

---

## 3. Lua 5.4 沙箱 v2 与宿主 API

- **可用标准库**：`table`、`string`、`utf8`、`math`（**禁用** `io`、`os`、`package`、`debug`、`require`、`pcall`、`xpcall`、`load`）。
- **资源上限**：单次执行硬超时 8s、内存 8 MiB、指令 200,000、最多 4 次 HTTP 请求、单次响应 ≤ 128 KiB、总网络读取 ≤ 256 KiB、输出 JSON ≤ 32 KiB。
- **只读全局表 `context`**（用于按卡片尺寸自适应输出）：
  ```lua
  local ctx = context or { colSpan = 2, rowSpan = 1, size = "2x1" }
  -- 字段：deviceSerial, pageId, cardId, templateId, title, col(0..2), row(0..1), colSpan(1..3), rowSpan(1..2), size("1x1".."3x2")
  ```
- **只读全局表 `event`**（`0x42 DASHBOARD_ACTION` 旋钮按压卡片回调，仅按压触发或 Dry-run 传入 `action` 时非 `nil`）：
  ```lua
  if event and event.type == "press" then
    -- 可在此更新 storage（如轮换样式/翻页）或调用接口，返回的新数据会立即刷新 DD05 屏幕
    log.info("pressed on " .. tostring(event.pageId) .. " cellIndex=" .. tostring(event.cellIndex))
  end
  ```
  > 注意：`event.cellIndex` 是最近一次 `0x25` 下发的 `Cells` 数组下标（`0..5`），并非固定六格位置编号。
- **配置读取 `config`**：
  - `config.get(key)`：按 `card > global > manifest default` 优先级读取。
  - `config.get_global(key)`：仅读取插件级全局配置（含加密 `secret`）。
- **网络请求 `http.request`**（支持 GET/POST/PUT/PATCH/DELETE，禁止跨域自动重定向）：
  ```lua
  local res = http.request({
    url = "https://api.example.com/v1/data",
    method = "GET",
    headers = { ["Accept"] = "application/json", ["User-Agent"] = "JOBYHub-Plugin/1.0" },
    body = nil,
    timeout_ms = 5000
  })
  -- 返回 { ok = true/false, status = 200, headers = {...}, body = "...", error = nil | "..." }
  ```
- **JSON 编解码**：`json.decode(str)`、`json.encode(val)`。
- **私有 KV 存储 `storage`**（按 `(plugin_id, card_id)` 隔离，≤ 64 KiB、≤ 64 keys，成功返回后原子提交）：
  - `storage.get(key)`、`storage.set(key, value)`、`storage.delete(key)`。
- **调试日志 `log`**（Dry-run 回显，自动脱敏 `secret`）：
  - `log.info(msg)`、`log.warn(msg)`、`log.error(msg)`。

---

## 4. `0x25 SET_DASHBOARD` 返回值严格协议

`main.lua` 最终 `return { ... }` 必须遵守以下全部规则，否则宿主在 `schema` 阶段拒绝（完整字段说明与示例见 [references/lua-plugin-card-protocol.zh-CN.md](references/lua-plugin-card-protocol.zh-CN.md)）：

1. **禁止返回宿主字段**：绝不能包含 `Col`、`Row`、`ColSpan`、`RowSpan`、`Title`、`Type`，且**不能包含未定义字段或 `null`**；唯一允许的协议外扩展字段为可选的 `actionResult = { type = "...", ... }`（宿主会剥离并透传供试运行观测，当前阶段暂不执行副作用，且同样受凭据防泄漏校验）。
2. **字节长度按 UTF-8 计算**（1 个常用汉字 = 3 字节）；`Color` 必须为 6 位十六进制 `#RRGGBB`。
3. **五类 `dataType` 返回结构**：
   - `dataType: "metric"`（数值卡）：
     - `Value`（必填，1～32B，展开后 ≤ 12 字符，**仅允许 `0-9 . , % : + - /` 与空格**，单位字母放 `Unit`）
     - `Unit`（可选，0～16B，单行）、`Caption`（可选，1～64B，**禁止与 `Percent` 同用**）、`TargetDate`（`YYYY-MM-DD`，用 `{DAYS}` 时必填）。无 `Percent` 时**禁止返回 `Color`**。
   - `dataType: "progress"`（进度卡）：
     - `Value`（必填，规则同上）、`Percent`（必填，整数 `0..=100`，**禁止返回 `Caption`**）、`Unit`（可选，0～16B）、`Color`（可选，`#RRGGBB`）。
   - `dataType: "list"`（列表卡）：
     - `Items`（必填，0～8 项数组）；每项仅允许 `Text`（必填，1～48B，**禁止 `\r`/`\n`**，务必按 `utf8.codes` 截断）、`Done`（可选 bool，与 `Percent` 互斥）、`Percent`（可选整数 `0..=100`，与 `Done` 互斥）、`Color`（可选 `#RRGGBB`，**仅携带 `Percent` 时允许**）。
   - `dataType: "text"`（文字卡）：
     - `Text`（必填，1～128B，允许 `\n`）、`Style`（可选 `"NORMAL"` | `"LARGE"` | `"HUGE"`）。**不支持 `Color`**。
   - `dataType: "chart"`（图表卡）：
     - `Style`（当 `manifest.chartType` 为空时可返回 `"LINE"` | `"AREA"` | `"BAR"` | `"RING"`）
     - `Points`（`line`/`area` 必填 2～16 个整数，`bar` 必填 1～16 个整数，`ring` 禁止）
     - `Percent`（`ring` 必填 `0..=100` 整数，`line`/`area`/`bar` 禁止）
     - `Value`（可选，≤ 12 字符数字串）、`Unit`（可选，0～16B）、`Color`（可选，`#RRGGBB`）。

---

## 5. 交付检查清单

- [ ] `manifest.json` 的 `id` 与目录名一致，所有请求域名均已列入 `permissions.allowed_domains`。
- [ ] `main.lua` 未返回 `Col`/`Row`/`ColSpan`/`RowSpan`/`Title`/`Type`，且无未定义字段。
- [ ] `Value` 不含英文字母（`M`/`K`/`万` 放入 `Unit`）；中文或长标题已用 `utf8.codes` 按字节安全截断。
- [ ] 已适配 `context.colSpan` / `context.rowSpan`（1×1～3×2），且提供了 `config_schema` 供配置区切换显示效果。
- [ ] 已给出 `.zip` 打包命令及 Web Hub 导入 / Dry-run 验证步骤。
