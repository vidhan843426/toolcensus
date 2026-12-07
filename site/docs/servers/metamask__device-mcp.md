# `@metamask/device-mcp`

| | |
|---|---|
| Latest observed version | `0.11.0` |
| Status | ok |
| Weekly downloads | 59059 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:ae0cb556dbf1ba0a` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 19 of 29 tools.
    - Consider `additionalProperties: false` on the input schema of 22 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 2 |
| `maintainer_count` | 6 |
| `releases_last_90d` | 10 |
| `median_days_between_releases` | 7.22 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (29)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `device_app_state` | readOnlyHint | yes | no | `c88df3fc4a2f` |
| `device_clipboard` | — | yes | no | `b536be640ddb` |
| `device_close_app` | — | yes | no | `94cf4eee1864` |
| `device_context` | — | yes | no | `e7ef1b0765ca` |
| `device_dismiss_alert` | — | yes | no | `6df945ef7004` |
| `device_dismiss_keyboard` | — | no | no | `1ccfdf9a8d53` |
| `device_generate_locators` | readOnlyHint | no | no | `4f811db237da` |
| `device_get_alert_text` | readOnlyHint | no | no | `e130f651bc48` |
| `device_get_element_text` | — | no | no | `f46486352632` |
| `device_get_window_size` | readOnlyHint | no | no | `5b120b344150` |
| `device_info` | readOnlyHint | no | no | `735b85ff4c45` |
| `device_list_devices` | readOnlyHint | no | no | `58138c20663f` |
| `device_logs` | readOnlyHint | no | no | `63b24bbf0c59` |
| `device_long_press` | — | no | no | `3e73327330d2` |
| `device_open_app` | — | yes | no | `ecf0431c7535` |
| `device_press_button` | — | yes | no | `620d2e03ffcf` |
| `device_screen_recording` | — | yes | no | `5876a46dd012` |
| `device_screenshot` | readOnlyHint | no | no | `e745c4b96536` |
| `device_scroll_to_element` | — | no | no | `614236ecdf6b` |
| `device_select_device` | — | yes | no | `7efb06bf159a` |
| `device_snapshot` | readOnlyHint | no | no | `5780509fc0c4` |
| `device_swipe` | — | yes | no | `1010d605e45c` |
| `device_tap_coordinates` | — | yes | no | `a3808b757467` |
| `device_tap_element` | — | no | no | `cbcd604d1b9c` |
| `device_type` | — | yes | no | `ac438712fc1a` |
| `device_wait_for` | — | no | no | `277f91de24a6` |
| `hermes_cdp` | — | yes | no | `88c82063b94e` |
| `hermes_targets` | readOnlyHint | no | no | `052134ef6746` |
| `webview_cdp` | — | yes | no | `5208abec0736` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `0.5.0` → `0.7.0` | `device_clipboard` | description_changed | length 153 -&gt; 180 |
| week 2026-47 | `0.7.0` → `0.8.0` | `device_dismiss_keyboard` | description_changed | length 103 -&gt; 222 |
| week 2026-47 | `0.7.0` → `0.8.0` | `device_press_button` | description_changed | length 83 -&gt; 175 |
| week 2026-47 | `0.7.0` → `0.8.0` | `device_scroll_to_element` | description_changed | length 191 -&gt; 285 |
| week 2026-47 | `0.7.0` → `0.8.0` | `device_scroll_to_element` | input_schema_changed (schema_other) | property 'direction': enum values added; property 'maxAttempts' changed (annotations/descriptions) |
| week 2026-47 | `0.7.0` → `0.8.0` | `device_wait_for` | description_changed | length 132 -&gt; 185 |
| week 2026-48 | `0.8.0` → `0.9.0` | `device_dismiss_keyboard` | description_changed | length 222 -&gt; 342 |
| week 2026-48 | `0.8.0` → `0.9.0` | `device_type` | description_changed | length 157 -&gt; 209 |
| week 2026-49 | `0.9.0` → `0.10.0` | `device_type` | description_changed | length 209 -&gt; 196 |
| week 2026-50 | `0.10.0` → `0.11.0` | `device_get_element_text` | description_changed | length 200 -&gt; 295 |
| week 2026-50 | `0.10.0` → `0.11.0` | `device_long_press` | description_changed | length 126 -&gt; 221 |
| week 2026-50 | `0.10.0` → `0.11.0` | `device_scroll_to_element` | description_changed | length 285 -&gt; 380 |
| week 2026-50 | `0.10.0` → `0.11.0` | `device_tap_element` | description_changed | length 174 -&gt; 269 |
| week 2026-50 | `0.10.0` → `0.11.0` | `device_wait_for` | description_changed | length 185 -&gt; 280 |


