---
name: joby-hub-card-skill
description: Develop, validate, package (.zip), and dry-run custom Lua card plugins for JOBY Hub and the DD05 information workbench using the Lua sandbox v2 host API and 0x25 SET_DASHBOARD card display protocol.
---

# JOBY Hub Lua Plugin Skill · Host v2 / DD05 0x25

**English** · [简体中文](SKILL.zh-CN.md)

When a user asks to build a custom Lua card plugin for the **JOBY Hub / DD05 Information Workbench**, strictly follow this skill to complete the design, implementation, validation, `.zip` packaging, import, and dry-run verification loop.

## Online Protocol & Repository Links

- **Card Display Protocol (`0x25 SET_DASHBOARD`)**: [references/lua-plugin-card-protocol.md](https://github.com/UlanziTechnology/joby-hub-card-skill/blob/main/references/lua-plugin-card-protocol.md) ([简体中文](https://github.com/UlanziTechnology/joby-hub-card-skill/blob/main/references/lua-plugin-card-protocol.zh-CN.md))
- **Skill Repository**: https://github.com/UlanziTechnology/joby-hub-card-skill
- **Skill Source (`SKILL.md`)**: https://github.com/UlanziTechnology/joby-hub-card-skill/blob/main/SKILL.md

---

## 1. Workflow (Develop → Package → Import → Dry-Run)

1. **Clarify requirements and boundaries first**:
   - Identify the **data source** (prefer keyless public HTTPS APIs; place credentials in `scope: "global"` + `type: "secret"`; declare `permissions.local_network` for LAN/localhost services).
   - Identify the **display type** (`metric` / `progress` / `list` / `text` / `chart`) and **per-card configurable options** (`scope: "card"` entries in `config_schema`, so users can switch styles or metrics directly in card settings).
2. **Generate files using the standard directory layout**:
   ```text
   <plugin-id>/
   ├── manifest.json   # Required, UTF-8 JSON, ≤ 32 KiB
   ├── main.lua        # Required, Lua 5.4 script, ≤ 32 KiB
   └── icon.svg        # Optional, SVG/PNG icon, ≤ 64 KiB
   ```
   - `id` may only contain `[a-zA-Z0-9._-]`, cannot start with `.`, and must match the root folder name inside the `.zip`.
3. **Package as an importable `.zip`**:
   ```bash
   zip -r <plugin-id>.zip <plugin-id>/manifest.json <plugin-id>/main.lua <plugin-id>/icon.svg
   ```
   (Archive ≤ 512 KiB, uncompressed ≤ 1 MiB, max 16 files, no symlinks or `..` path traversal.)
4. **Import into JOBY Hub and dry-run**:
   - **Option A (Web Hub)**: Open `https://vibebar.ulanzistudio.com/` → Information Workbench → **Add card → Custom** → **Manage plugins** → click **Import `.zip`** to upload `<plugin-id>.zip` → click **Test run** to inspect live card preview and logs.
   - **Option B (Local HTTP API, ideal for AI agent auto-verification)**: JOBY Hub local service listens on `127.0.0.1:37861` (port range `37861–37865`):
     ```bash
     # Import a new plugin (or overwrite an existing plugin with the same id)
     NO_PROXY=127.0.0.1 curl -sS -X POST \
       -H "Content-Type: application/zip" \
       --data-binary "@<plugin-id>.zip" \
       http://127.0.0.1:37861/api/workbench/plugins/import

     # Dry-run test (supports draft card settings and simulated card dimensions)
     NO_PROXY=127.0.0.1 curl -sS -X POST \
       -H "Content-Type: application/json" \
       -d '{"cardSettings":{},"context":{"colSpan":2,"rowSpan":1}}' \
       http://127.0.0.1:37861/api/workbench/plugins/<plugin-id>/test
     ```

---

## 2. `manifest.json` Specification (`"schema_version": 2`)

```json
{
  "schema_version": 2,
  "id": "my-custom-card",
  "version": "1.0.0",
  "name": "Card display name (≤ 64B)",
  "description": "One-sentence summary (≤ 256B)",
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
      "label": "Access Token",
      "type": "secret",
      "scope": "global",
      "required": false,
      "description": "Encrypted locally by JOBY Hub; never returned to the frontend or exported"
    },
    {
      "key": "style_mode",
      "label": "Display Style",
      "type": "select",
      "scope": "card",
      "default": "AREA",
      "options": [
        { "label": "Area", "value": "AREA" },
        { "label": "Line", "value": "LINE" },
        { "label": "Bar", "value": "BAR" }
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

### Manifest Hard Constraints
- `dataType` must be one of: `"metric"` | `"progress"` | `"list"` | `"text"` | `"chart"`.
- When `dataType` is `"chart"`:
  - For a fixed chart style, set `"chartType": "line" | "area" | "bar" | "ring"`.
  - To let users switch `LINE` / `AREA` / `BAR` dynamically from card settings, omit `"chartType"` (or set it to `null`) and have `main.lua` return `Style = "LINE" | "AREA" | "BAR"`.
- `refresh_seconds`: integer in `5..=86400`.
- `config_schema`: up to 32 entries, supporting 5 types: `string`, `number`, `boolean`, `select` (requires non-empty `options`), and `secret` (**must use `scope: "global"` and must not declare `default`**).
- `permissions.allowed_domains`: bare hostnames only (e.g., `"api.npmjs.org"`), with no scheme, port, or wildcard `*`.
- `actions.press` (recommended; backward-compatible with `openAction`): supports `open_url` (`url`), `open_app` (`app_name`), `device_page` (`page`: `schedule` | `clock` | `reminders`), `script` (handled via Lua `event` callback only), and `none`.

---

## 3. Lua 5.4 Sandbox v2 & Host API

- **Allowed standard libraries**: `table`, `string`, `utf8`, `math` (**disabled**: `io`, `os`, `package`, `debug`, `require`, `pcall`, `xpcall`, `load`).
- **Resource limits**: 8s hard timeout per run, 8 MiB memory, 200,000 instructions, max 4 HTTP requests, ≤ 128 KiB per response, ≤ 256 KiB total network read, ≤ 32 KiB output JSON.
- **Read-only global table `context`** (for adapting output to card dimensions):
  ```lua
  local ctx = context or { colSpan = 2, rowSpan = 1, size = "2x1" }
  -- Fields: deviceSerial, pageId, cardId, templateId, title, col(0..2), row(0..1), colSpan(1..3), rowSpan(1..2), size("1x1".."3x2")
  ```
- **Read-only global table `event`** (`0x42 DASHBOARD_ACTION` dial/card press callback; non-`nil` only on press trigger or when dry-run passes `action`):
  ```lua
  if event and event.type == "press" then
    -- Update storage (e.g. cycle chart style/page) or call an API; the returned data immediately refreshes the DD05 screen
    log.info("pressed on " .. tostring(event.pageId) .. " cellIndex=" .. tostring(event.cellIndex))
  end
  ```
  > Note: `event.cellIndex` is the `0..5` index into the most recent `0x25` `Cells` array, not a fixed 6-cell grid slot index.
- **Configuration `config`**:
  - `config.get(key)`: resolves with priority `card > global > manifest default`.
  - `config.get_global(key)`: reads plugin-wide global config only (including decrypted `secret` values).
- **Network requests `http.request`** (supports GET/POST/PUT/PATCH/DELETE; cross-domain auto-redirects are blocked):
  ```lua
  local res = http.request({
    url = "https://api.example.com/v1/data",
    method = "GET",
    headers = { ["Accept"] = "application/json", ["User-Agent"] = "JOBYHub-Plugin/1.0" },
    body = nil,
    timeout_ms = 5000
  })
  -- Returns { ok = true/false, status = 200, headers = {...}, body = "...", error = nil | "..." }
  ```
- **JSON codec**: `json.decode(str)`, `json.encode(val)`.
- **Private KV store `storage`** (isolated per `(plugin_id, card_id)`, ≤ 64 KiB, ≤ 64 keys, committed atomically on successful return):
  - `storage.get(key)`, `storage.set(key, value)`, `storage.delete(key)`.
- **Debug logging `log`** (echoed in dry-run results, automatically redacts `secret` values):
  - `log.info(msg)`, `log.warn(msg)`, `log.error(msg)`.

---

## 4. Strict `0x25 SET_DASHBOARD` Return-Value Protocol

The table returned by `main.lua` (`return { ... }`) must satisfy all rules below or the host rejects it at the `schema` stage (see [references/lua-plugin-card-protocol.md](references/lua-plugin-card-protocol.md) for complete field tables and examples):

1. **Never return host-owned fields**: must NOT include `Col`, `Row`, `ColSpan`, `RowSpan`, `Title`, or `Type`, and must NOT contain undefined fields or `null`. The only permitted non-protocol extension field is optional `actionResult = { type = "...", ... }` (stripped by the host and surfaced for dry-run inspection; side effects are not executed at this stage, and credential leak checks still apply).
2. **All text limits are measured in UTF-8 bytes** (one common CJK character = 3 bytes); `Color` must be a 6-digit hex string `#RRGGBB`.
3. **Return shapes by `dataType`**:
   - `dataType: "metric"` (Metric card):
     - `Value` (required, 1–32B, ≤ 12 chars after placeholder expansion, **only `0-9 . , % : + - /` and spaces allowed**; put letters/units in `Unit`)
     - `Unit` (optional, 0–16B, single-line), `Caption` (optional, 1–64B, **mutually exclusive with `Percent`**), `TargetDate` (`YYYY-MM-DD`, required when using `{DAYS}`). **Do not return `Color`** when `Percent` is absent.
   - `dataType: "progress"` (Progress card):
     - `Value` (required, same rules as above), `Percent` (required integer `0..=100`, **must not return `Caption`**), `Unit` (optional, 0–16B), `Color` (optional `#RRGGBB`).
   - `dataType: "list"` (List card):
     - `Items` (required array, 0–8 items); each item allows only `Text` (required, 1–48B, **no `\r`/`\n`**, truncate safely via `utf8.codes`), `Done` (optional bool, mutually exclusive with `Percent`), `Percent` (optional integer `0..=100`, mutually exclusive with `Done`), `Color` (optional `#RRGGBB`, **allowed only when `Percent` is present**).
   - `dataType: "text"` (Text card):
     - `Text` (required, 1–128B, `\n` allowed), `Style` (optional `"NORMAL"` | `"LARGE"` | `"HUGE"`). **`Color` is not supported**.
   - `dataType: "chart"` (Chart card):
     - `Style` (when `manifest.chartType` is unset, return `"LINE"` | `"AREA"` | `"BAR"` | `"RING"`)
     - `Points` (required for `line`/`area` with 2–16 integers, required for `bar` with 1–16 integers, forbidden for `ring`)
     - `Percent` (required for `ring` with integer `0..=100`, forbidden for `line`/`area`/`bar`)
     - `Value` (optional, ≤ 12-char numeric string), `Unit` (optional, 0–16B), `Color` (optional `#RRGGBB`).

---

## 5. Delivery Checklist

- [ ] `manifest.json` `id` matches the directory name, and every requested host is listed in `permissions.allowed_domains`.
- [ ] `main.lua` does not return `Col`/`Row`/`ColSpan`/`RowSpan`/`Title`/`Type`, undefined keys, or `null`.
- [ ] `Value` contains no letters (put `M`/`K`/units in `Unit`); long or CJK text is safely truncated by UTF-8 byte length using `utf8.codes`.
- [ ] Layout adapts to `context.colSpan` / `context.rowSpan` (`1x1`–`3x2`), and `config_schema` exposes useful per-card display options.
- [ ] Provided the `.zip` packaging command along with Web Hub import and dry-run verification steps.
