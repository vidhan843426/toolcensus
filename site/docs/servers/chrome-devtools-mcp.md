# `chrome-devtools-mcp`

| | |
|---|---|
| Latest observed version | `1.17.0` |
| Status | ok |
| Weekly downloads | 3710601 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.ChromeDevTools/chrome-devtools-mcp |
| Surface hash | `sha256:51cbb02cdddb24c0` |



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 0 |
| `maintainer_count` | 3 |
| `releases_last_90d` | 9 |
| `median_days_between_releases` | 5.68 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (38)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `click` | readOnlyHint | yes | yes | `c66737aa7898` |
| `close_page` | readOnlyHint | yes | yes | `b043cf630cd7` |
| `drag` | readOnlyHint | yes | yes | `eeb2a07eed86` |
| `emulate` | readOnlyHint | yes | yes | `5843d50900af` |
| `evaluate_script` | readOnlyHint | yes | yes | `af8ad33eb2f8` |
| `fill` | readOnlyHint | yes | yes | `d3f6dd367a1a` |
| `fill_form` | readOnlyHint | yes | yes | `ecd34b0b7a03` |
| `get_console_message` | readOnlyHint | yes | yes | `c5e974ba5928` |
| `get_css_styles` | readOnlyHint | yes | yes | `9c1d57a8f8d4` |
| `get_devtools_comments` | readOnlyHint | yes | yes | `297361b96280` |
| `get_network_request` | readOnlyHint | yes | yes | `d2fe32047544` |
| `handle_dialog` | readOnlyHint | yes | yes | `9f29d4da0c4d` |
| `hover` | readOnlyHint | yes | yes | `a884dd06835b` |
| `lighthouse_audit` | readOnlyHint | yes | yes | `4234ff6de249` |
| `list_console_messages` | readOnlyHint | yes | yes | `3539cc317616` |
| `list_network_requests` | readOnlyHint | yes | yes | `ebe20a6592a7` |
| `list_pages` | readOnlyHint | no | yes | `5dcff5be9bee` |
| `navigate_page` | readOnlyHint | yes | yes | `74ba9498f961` |
| `new_page` | readOnlyHint | yes | yes | `debd9f89eb2a` |
| `open_devtools` | readOnlyHint | yes | yes | `59584c2f6a86` |
| `performance_analyze_custom_track` | readOnlyHint | yes | yes | `4239df3c4007` |
| `performance_analyze_insight` | readOnlyHint | yes | yes | `f155d05fb475` |
| `performance_start_trace` | readOnlyHint | yes | yes | `37e876a0cc19` |
| `performance_stop_trace` | readOnlyHint | yes | yes | `52aa9f649258` |
| `press_key` | readOnlyHint | yes | yes | `317558a0858f` |
| `resize_page` | readOnlyHint | yes | yes | `d72e12d79237` |
| `resolve_devtools_comment` | readOnlyHint | yes | yes | `5093b1af343a` |
| `reveal_in_devtools` | readOnlyHint | yes | yes | `96ea6c9584ce` |
| `screencast_start` | readOnlyHint | yes | yes | `f047b7e4d430` |
| `screencast_stop` | readOnlyHint | yes | yes | `54030d4a8c85` |
| `select_page` | readOnlyHint | yes | yes | `e2e65a2963bf` |
| `set_logpoints` | readOnlyHint | yes | yes | `91cf9f244253` |
| `take_heapsnapshot` | readOnlyHint | yes | yes | `6bf0c536a019` |
| `take_screenshot` | readOnlyHint | yes | yes | `68a4eb802179` |
| `take_snapshot` | readOnlyHint | yes | yes | `4e54a6c4b866` |
| `type_text` | readOnlyHint | yes | yes | `0602a661ed3d` |
| `upload_file` | readOnlyHint | yes | yes | `ab7f2dbb65c5` |
| `wait_for` | readOnlyHint | yes | yes | `7e0df49572f3` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-47 | `1.12.0` → `1.13.0` | `set_logpoints` | tool_added |  |
| week 2026-47 | `1.12.0` → `1.13.0` | `performance_start_trace` | input_schema_changed (schema_other) | property 'ignoreCache' changed (annotations/descriptions) |
| week 2026-47 | `1.12.0` → `1.13.0` | `press_key` | description_changed | length 166 -&gt; 323 |
| week 2026-47 | `1.12.0` → `1.13.0` | `wait_for` | input_schema_changed (schema_other) | property 'text' changed (annotations/descriptions) |
| week 2026-49 | `1.13.0` → `1.14.0` | `get_css_styles` | description_changed | length 608 -&gt; 1124 |
| week 2026-49 | `1.13.0` → `1.14.0` | `get_css_styles` | input_schema_changed (schema_widened) | property 'computedProperties' added (optional) |
| week 2026-49 | `1.13.0` → `1.14.0` | `list_console_messages` | input_schema_changed (schema_narrowed) | property 'serviceWorkerId' removed |
| week 2026-49 | `1.13.0` → `1.14.0` | `resize_page` | description_changed | length 66 -&gt; 152 |
| week 2026-49 | `1.13.0` → `1.14.0` | `take_screenshot` | input_schema_changed (schema_widened) | property 'omitBackground' added (optional) |
| week 2026-51 | `1.15.0` → `1.16.0` | `get_devtools_comments` | tool_added |  |
| week 2026-51 | `1.15.0` → `1.16.0` | `open_devtools` | tool_added |  |
| week 2026-51 | `1.15.0` → `1.16.0` | `resolve_devtools_comment` | tool_added |  |
| week 2026-51 | `1.15.0` → `1.16.0` | `reveal_in_devtools` | tool_added |  |
| week 2026-51 | `1.15.0` → `1.16.0` | `take_snapshot` | input_schema_changed (schema_widened) | property 'selector' added (optional) |
| week 2026-52 | `1.16.0` → `1.17.0` | `performance_analyze_custom_track` | tool_added |  |
| week 2026-52 | `1.16.0` → `1.17.0` | `screencast_start` | description_changed | length 57 -&gt; 110 |
| week 2026-52 | `1.16.0` → `1.17.0` | `screencast_start` | input_schema_changed (schema_widened) | property 'browserWindow' added (optional) |
| week 2026-52 | `1.16.0` → `1.17.0` | `take_snapshot` | input_schema_changed (schema_narrowed) | property 'selector' removed |


