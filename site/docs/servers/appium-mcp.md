# `appium-mcp`

| | |
|---|---|
| Latest observed version | `3.3.12` |
| Status | ok |
| Weekly downloads | 24234 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:66ad5beda63b8366` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 16 |
| `maintainer_count` | 5 |
| `releases_last_90d` | 49 |
| `median_days_between_releases` | 0.65 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (32)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `appium_alert` | openWorldHint, readOnlyHint | yes | yes | `d15f74fce11a` |
| `appium_app_lifecycle` | openWorldHint, readOnlyHint | yes | yes | `a239c805187a` |
| `appium_context` | openWorldHint, readOnlyHint | yes | yes | `0efe76a897fd` |
| `appium_drag_and_drop` | openWorldHint, readOnlyHint | no | yes | `62bc56a8b6d8` |
| `appium_driver_settings` | openWorldHint, readOnlyHint | yes | yes | `377ffa9acb9d` |
| `appium_find_element` | openWorldHint, readOnlyHint | yes | yes | `4a7e45ecf8c3` |
| `appium_find_elements` | openWorldHint, readOnlyHint | yes | yes | `73c41806457e` |
| `appium_generate_tests` | openWorldHint, readOnlyHint | yes | yes | `77a7fc8d9da4` |
| `appium_geolocation` | openWorldHint, readOnlyHint | yes | yes | `6dd87142b83d` |
| `appium_gesture` | openWorldHint, readOnlyHint | yes | yes | `2bf62ebdd5f0` |
| `appium_get_active_element` | openWorldHint, readOnlyHint | no | yes | `0ad5efad282e` |
| `appium_get_element_attribute` | openWorldHint, readOnlyHint | yes | yes | `69ead406484a` |
| `appium_get_page_source` | openWorldHint, readOnlyHint | no | yes | `1c3cd3c1bddb` |
| `appium_get_text` | openWorldHint, readOnlyHint | yes | yes | `a1efa1cc3dd6` |
| `appium_get_window_size` | openWorldHint, readOnlyHint | no | yes | `d672b747ffba` |
| `appium_mobile_clipboard` | openWorldHint, readOnlyHint | yes | yes | `006591b1b7aa` |
| `appium_mobile_device_control` | openWorldHint, readOnlyHint | yes | yes | `ee5205cb6468` |
| `appium_mobile_device_info` | openWorldHint, readOnlyHint | yes | yes | `194c8752a60b` |
| `appium_mobile_file` | openWorldHint, readOnlyHint | yes | yes | `1f6f69e52bee` |
| `appium_mobile_keyboard` | openWorldHint, readOnlyHint | yes | yes | `142e8367f21a` |
| `appium_mobile_permissions` | openWorldHint, readOnlyHint | yes | yes | `e66f37563224` |
| `appium_mobile_press_key` | openWorldHint, readOnlyHint | no | yes | `686deb8eda97` |
| `appium_orientation` | openWorldHint, readOnlyHint | yes | yes | `ed769fbbb51d` |
| `appium_perform_actions` | openWorldHint, readOnlyHint | yes | yes | `10fce2dcc149` |
| `appium_prepare_ios_real_device` | openWorldHint, readOnlyHint | yes | yes | `8bb748136437` |
| `appium_screen_recording` | openWorldHint, readOnlyHint | yes | yes | `6f9218883efd` |
| `appium_screenshot` | openWorldHint, readOnlyHint | no | yes | `9ee0716f7130` |
| `appium_session_management` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `84219feb2b57` |
| `appium_set_value` | openWorldHint, readOnlyHint | yes | yes | `19ea717cd28e` |
| `generate_locators` | openWorldHint, readOnlyHint | no | yes | `4050528391a6` |
| `prepare_ios_simulator` | openWorldHint, readOnlyHint | yes | yes | `fe2f89e0a33a` |
| `select_device` | openWorldHint, readOnlyHint | yes | yes | `2419aa7ffa73` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `1.99.0` → `1.99.2` | `appium_screen_recording` | input_schema_changed (schema_other) | property 'videoScale': pattern changed |
| week 2026-52 | `3.0.0` → `3.3.12` | `appium_get_page_source` | input_schema_changed (schema_other) | property 'selector' changed (annotations/descriptions) |


