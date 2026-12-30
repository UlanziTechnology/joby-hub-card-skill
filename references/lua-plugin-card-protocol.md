# JOBY Hub Lua Custom Card Plugin Display Protocol

**English** · [简体中文](lua-plugin-card-protocol.zh-CN.md)

- **Target Host**: JOBY Hub Lua Plugin Host v2
- **Hardware Protocol**: DD05 `0x25 SET_DASHBOARD`
- **Audience**: Custom card plugin developers and AI-assisted plugin generation (see companion Skill in [SKILL.md](../SKILL.md))

---

## 1. Core Protocol Principles

1. **Pure data contract — no manual drawing**: `main.lua` only fetches and computes data, returning a Lua table (serialized as a JSON object). The JOBY Hub host handles field projection, strict schema validation, and differential `0x25 SET_DASHBOARD` updates, while DD05 firmware renders the layout on screen.
2. **Host-owned fields (do not override)**: The following 6 fields are owned by the workbench layout and plugin manifest. **Your script return value must never include them**, or the host will reject it at the `schema` stage:
   - `Col`, `Row`, `ColSpan`, `RowSpan`, `Title`, `Type`
3. **Strict validation**:
   - Rejects all undefined fields, duplicate fields, and explicit `null` values.
   - All text length limits are measured in **UTF-8 bytes** (one common CJK character takes 3 bytes).
   - Total JSON payload across all cards on a single page is capped at **8192 bytes**.
   - `Color` accepts only standard 6-digit hex `#RRGGBB` (e.g. `#16A34A`, `#E0312B`).

---

## 2. Card Context (Read-Only Global `context`)

Whenever a custom card is placed in the Information Workbench and bound to a plugin, the host injects a read-only global table **`context`** into the Lua sandbox on every scheduled refresh and dry-run, allowing one plugin to adapt its output to the current page, position, and size:

```lua
-- Example structure of the read-only global `context` table
context = {
  deviceSerial = "D0D36I024U3670001", -- Bound DD05 serial number (empty string during unbound dry-run)
  pageId       = "dashboard_1",       -- Workbench page: dashboard_1 | dashboard_2 | dashboard_3
  cardId       = "card-1733660000",   -- Unique card ID
  templateId   = "custom-2x1",        -- Custom layout template ID (custom-1x1 .. custom-3x2)
  title        = "Sales Tracker",     -- Card title set in the web console
  col          = 0,                   -- Top-left column index (0..2)
  row          = 0,                   -- Top-left row index (0..1)
  colSpan      = 2,                   -- Width in columns (1..3)
  rowSpan      = 1,                   -- Height in rows (1..2)
  size         = "2x1",               -- Convenience size string ("1x1"|"1x2"|"2x1"|"2x2"|"3x1"|"3x2")
}
```

### Size Adaptation Guidelines
- `1x1`: Most compact; prefer a short `METRIC` value (≤ 6 chars) or a `LIST` of 2–3 brief items.
- `2x1` / `1x2`: Suitable for metrics with `Caption` / `Percent`, 3–4 list items, or 6–10 point line/bar charts.
- `2x2` / `3x1` / `3x2`: Suitable for up to 8 `LIST` items, up to 16 `CHART` points, or multi-line `TEXT` (≤ 128 bytes).

---

## 2.5 Card Press Callback Event (Read-Only Global `event`, from `0x42 DASHBOARD_ACTION`)

When the user presses a plugin-bound card on the DD05 screen, the device reports `0x42 DASHBOARD_ACTION` (`{ "PageID", "CellIndex" }`, where `CellIndex` is the `0..5` index in the most recently sent `0x25` `Cells` array, **not a fixed 6-cell grid slot**). The host routes it to the corresponding installed plugin, triggers an immediate run, and injects the read-only global table **`event`** (for scheduled background refreshes, `event` is `nil`):

```lua
-- Non-nil only on 0x42 press callbacks (or dry-run with `action`)
event = {
  type      = "press",       -- Action type: currently always "press"
  pageId    = "dashboard_1", -- Workbench page ID
  cellIndex = 0,             -- Cells array index reported by 0x42 (0..5)
}
```

When `event and event.type == "press"`, the plugin can update `storage` (e.g., cycle chart styles, paginate, or invoke an API) and return updated card content. The host atomically commits `storage` and pushes the updated `0x25` diff to the screen immediately.

---

## 3. Five Card Display Protocols

Declare `dataType` (and optionally `chartType` for charts) in `manifest.json`. The host injects protocol `Type` (and `Style`) and validates the returned table strictly.

### 3.1 Metric Card: `dataType: "metric"` → Protocol `METRIC`

Displays a single primary numeric metric with optional unit and caption.

| Field | Type | Required | Constraints & Rules |
| :--- | :--- | :--- | :--- |
| `Value` | `string` | **Yes** | 1–32 bytes (UTF-8), **≤ 12 chars** after expansion; normal characters limited to `0-9 . , % : + - /` and spaces (supports built-in placeholders like `{DAYS}`) |
| `Unit` | `string` | No | 0–16 bytes, single-line text |
| `Caption` | `string` | No | 1–64 bytes, no control characters; **mutually exclusive with `Percent`** |
| `TargetDate` | `string` | No | Gregorian `YYYY-MM-DD`; **required** when `Value` or `Caption` uses `{DAYS}` |

> Note: A plain `metric` card without `Percent` **must not** return `Color` (firmware allows `Color` on `METRIC` only when `Percent` is present).

**Example (`main.lua`)**:
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
local caption = ctx.colSpan >= 2 and "+12.4% vs yesterday · Live" or "+12.4%"
return {
  Value = "128.4",
  Unit = "K",
  Caption = caption,
}
```

---

### 3.2 Progress Card: `dataType: "progress"` → Protocol `METRIC` (with Progress Bar)

Extends `METRIC` with a required progress bar percentage.

| Field | Type | Required | Constraints & Rules |
| :--- | :--- | :--- | :--- |
| `Value` | `string` | **Yes** | 1–32 bytes, ≤ 12 chars after expansion |
| `Percent` | `integer` | **Yes** | `0..=100`; **must not return `Caption`** |
| `Unit` | `string` | No | 0–16 bytes, single-line text |
| `Color` | `string` | No | `#RRGGBB` progress bar color (defaults to `#E0312B`) |

**Example (`main.lua`)**:
```lua
return {
  Value = "78",
  Unit = "%",
  Percent = 78,
  Color = "#16A34A",
}
```

---

### 3.3 List Card: `dataType: "list"` → Protocol `LIST`

Displays checklists, to-dos, or per-item progress bars.

| Field | Type | Required | Constraints & Rules |
| :--- | :--- | :--- | :--- |
| `Items` | `array<ListItem>` | **Yes** | `0..=8` items |

Each `ListItem` allows only these 4 fields:

| Field | Type | Required | Constraints & Rules |
| :--- | :--- | :--- | :--- |
| `Text` | `string` | **Yes** | 1–48 bytes (UTF-8), **no line breaks** (`\r`/`\n`) |
| `Done` | `boolean` | No | Completion checkbox state; **mutually exclusive with `Percent`** |
| `Percent` | `integer` | No | `0..=100` per-item progress bar; **mutually exclusive with `Done`** |
| `Color` | `string` | No | `#RRGGBB`; **allowed only when `Percent` is present** |

**Example (`main.lua`)**:
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
local limit = ctx.rowSpan >= 2 and 6 or 3
local items = {}
for i = 1, limit do
  items[i] = { Text = "SKU-" .. i .. " In Stock", Percent = 80 - i * 5, Color = "#2563EB" }
end
return { Items = items }
```

---

### 3.4 Text Card: `dataType: "text"` → Protocol `TEXT`

Displays multi-line summaries, notices, or reminders.

| Field | Type | Required | Constraints & Rules |
| :--- | :--- | :--- | :--- |
| `Text` | `string` | **Yes** | 1–128 bytes (UTF-8), `\n` line breaks allowed |
| `Style` | `string` | No | `"NORMAL"` (default) \| `"LARGE"` \| `"HUGE"` |

> Note: `TEXT` cards **do not support `Color`**.

**Example (`main.lua`)**:
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
return {
  Text = "On-call: Alice\nBackup: Bob",
  Style = ctx.size == "1x1" and "NORMAL" or "LARGE",
}
```

---

### 3.5 Chart Card: `dataType: "chart"` → Protocol `CHART`

Specify `"chartType"` in `manifest.json` (`"line"` / `"area"` / `"bar"` / `"ring"`), and the host automatically injects `Style` (or leave `"chartType"` unset/`null` and return `Style` from `main.lua`).

| Field | Type | Applicable `chartType` | Constraints & Rules |
| :--- | :--- | :--- | :--- |
| `Points` | `array<integer>` | **Required** for `line` / `area` / `bar`; **forbidden** for `ring` | `line`/`area`: **2–16** integers; `bar`: **1–16** integers; value range `-1_000_000_000..=1_000_000_000` |
| `Percent` | `integer` | **Required** for `ring`; **forbidden** for `line` / `area` / `bar` | `0..=100` |
| `Value` | `string` | Optional for all | ≤ 12 chars after expansion (primary chart value label) |
| `Unit` | `string` | Optional for all | 0–16 bytes |
| `Color` | `string` | Optional for all | `#RRGGBB` primary chart color |

**Example 1 (Line chart `chartType: "line"`)**:
```lua
local ctx = context or { colSpan = 1, rowSpan = 1, size = "1x1" }
local count = ctx.colSpan >= 2 and 12 or 6
local pts = {}
for i = 1, count do pts[i] = 100 - i * 6 end
return {
  Points = pts,
  Value = "28",
  Unit = "items",
  Color = "#2563EB",
}
```

**Example 2 (Ring chart `chartType: "ring"`)**:
```lua
return {
  Percent = 92,
  Value = "92%",
  Color = "#16A34A",
}
```

---

## 4. Common Schema Validation Errors (`error.stage == "schema"`)

| Common Cause | Fix |
| :--- | :--- |
| Return table includes `Title` / `Col` / `Type` | Remove host-owned fields; the host populates them from layout and manifest |
| `metric` card returns both `Caption` and `Percent` | Use only one; for progress bars set manifest `dataType` to `"progress"` and return `Percent` only |
| `metric` or `list` item returns `Color` without `Percent` | Only attach `#RRGGBB` `Color` when `Percent` is present |
| UTF-8 byte length exceeded (e.g., `Items[].Text` > 48B) | Truncate by UTF-8 byte count (≈ 16 CJK chars), not character count |
| `chartType: "line"` returns only 1 point or floating-point numbers | `Points` must be integers; `line`/`area` require ≥ 2 points, `bar` requires ≥ 1 point |
