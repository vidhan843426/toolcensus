# `@hypothesi/tauri-mcp-server`

| | |
|---|---|
| Latest observed version | `0.13.3` |
| Status | ok |
| Weekly downloads | 188389 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:f9c29277ef983968` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 7 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 5 |
| `median_days_between_releases` | 3.68 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (19)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `driver_session` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8c3056b68a5a` |
| `get_setup_instructions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `e2bdb6dda446` |
| `ipc_emit_event` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `c74ea27a873e` |
| `ipc_execute_command` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `936f16004c5c` |
| `ipc_get_backend_state` | openWorldHint, readOnlyHint | no | yes | `b39379041871` |
| `ipc_get_captured` | openWorldHint, readOnlyHint | no | yes | `2e240bcebd6a` |
| `ipc_monitor` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `deffad10b7d7` |
| `list_devices` | openWorldHint, readOnlyHint | no | yes | `54902b1a822f` |
| `manage_window` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `57ec89e13a6e` |
| `read_logs` | openWorldHint, readOnlyHint | yes | yes | `e2d3ef693ac7` |
| `webview_dom_snapshot` | openWorldHint, readOnlyHint | yes | yes | `8a1b60f3f4bd` |
| `webview_execute_js` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `0ffa729d799e` |
| `webview_find_element` | openWorldHint, readOnlyHint | yes | yes | `4b77e04d4da9` |
| `webview_get_pointed_element` | openWorldHint, readOnlyHint | no | yes | `7654da6d2b35` |
| `webview_interact` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `9d827aa41850` |
| `webview_keyboard` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `2eb80489fda0` |
| `webview_screenshot` | openWorldHint, readOnlyHint | no | yes | `3506349e0f41` |
| `webview_select_element` | openWorldHint, readOnlyHint | no | yes | `3df4dfa0ce0d` |
| `webview_wait_for` | openWorldHint, readOnlyHint | yes | yes | `87e91cef0617` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-50 | `0.13.2` → `0.13.3` | `ipc_execute_command` | input_schema_changed (schema_other) | property 'args' changed (annotations/descriptions) |
| week 2026-50 | `0.13.2` → `0.13.3` | `ipc_monitor` | description_changed | length 323 -&gt; 382 |
| week 2026-50 | `0.13.2` → `0.13.3` | `webview_execute_js` | description_changed | length 672 -&gt; 742 |


