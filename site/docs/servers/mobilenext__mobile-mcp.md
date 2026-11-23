# `@mobilenext/mobile-mcp`

| | |
|---|---|
| Latest observed version | `1.0.19` |
| Status | ok |
| Weekly downloads | 58742 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.mobile-next/mobile-mcp |
| Surface hash | `sha256:b5813367092e3b7e` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 33 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 13 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 17 |
| `median_days_between_releases` | 6.09 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (36)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `get_more_tools` | openWorldHint, readOnlyHint | yes | no | `9d669d1a4804` |
| `mobile_allocate_remote_device` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `23050b7143e0` |
| `mobile_batch_commands` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `c74be6b29a30` |
| `mobile_clear_app_data` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `44ff5e7146aa` |
| `mobile_click_on_screen_at_coordinates` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `524fde81aedb` |
| `mobile_clipboard` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `ece454381f8d` |
| `mobile_double_tap_on_screen` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `a07db8d2c6ae` |
| `mobile_drag_on_screen` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `020ecc65d954` |
| `mobile_fold_device` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `67cc86f8360e` |
| `mobile_get_crash` | openWorldHint, readOnlyHint | yes | no | `7b8eeb2d100c` |
| `mobile_get_device_logs` | openWorldHint, readOnlyHint | yes | no | `a00919da6ce1` |
| `mobile_get_foreground_app` | openWorldHint, readOnlyHint | yes | no | `2193695e401f` |
| `mobile_get_orientation` | openWorldHint, readOnlyHint | yes | no | `48bc979c24db` |
| `mobile_get_screen_size` | openWorldHint, readOnlyHint | yes | no | `cf0b7a74c180` |
| `mobile_install_app` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `d162a93093be` |
| `mobile_launch_app` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `c568977e6c71` |
| `mobile_list_apps` | openWorldHint, readOnlyHint | yes | no | `4e1a15e389e0` |
| `mobile_list_available_devices` | openWorldHint, readOnlyHint | no | no | `64dfd9fe3588` |
| `mobile_list_crashes` | openWorldHint, readOnlyHint | yes | no | `68182364f2da` |
| `mobile_list_elements_on_screen` | openWorldHint, readOnlyHint | yes | no | `e964066744dd` |
| `mobile_list_remote_devices` | openWorldHint, readOnlyHint | no | no | `ada87944e4ab` |
| `mobile_login_to_cloud_provider` | destructiveHint, openWorldHint, readOnlyHint | no | no | `d8d4a602cbe4` |
| `mobile_long_press_on_screen_at_coordinates` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `b2fed38a53ec` |
| `mobile_open_url` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `d966017baa51` |
| `mobile_press_button` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `388464ec2f3f` |
| `mobile_release_remote_device` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `6b8e9adac7f4` |
| `mobile_save_screenshot` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `0911f93d140f` |
| `mobile_set_location` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `62f1ac250622` |
| `mobile_set_orientation` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `32894d7862d4` |
| `mobile_start_screen_recording` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `a380948602ed` |
| `mobile_stop_screen_recording` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `2a64cdf1abe2` |
| `mobile_swipe_on_screen` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `d80df46f6a0b` |
| `mobile_take_screenshot` | openWorldHint, readOnlyHint | yes | no | `6d870cfedee5` |
| `mobile_terminate_app` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `a033ba7ebd64` |
| `mobile_type_keys` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `1c47d6b992a9` |
| `mobile_uninstall_app` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `703dee65d89a` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-44 | `1.0.12` → `1.0.14` | `get_more_tools` | description_changed | length 269 -&gt; 354 |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_drag_on_screen` | tool_added |  |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_allocate_remote_device` | description_changed | length 832 -&gt; 957 |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_batch_commands` | description_changed | length 1074 -&gt; 1296 |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_batch_commands` | input_schema_changed (schema_other) | property 'steps' changed (annotations/descriptions) |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_launch_app` | input_schema_changed (schema_other) | property 'arguments' added (optional); property 'environment' added (optional); property 'packageName' changed (annotations/descriptions) |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_list_elements_on_screen` | description_changed | length 345 -&gt; 368 |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_list_remote_devices` | description_changed | length 610 -&gt; 939 |
| week 2026-48 | `1.0.17` → `1.0.19` | `mobile_take_screenshot` | input_schema_changed (schema_widened) | property 'clip' added (optional) |


