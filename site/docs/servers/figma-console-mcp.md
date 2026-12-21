# `figma-console-mcp`

| | |
|---|---|
| Latest observed version | `2.5.2` |
| Status | ok |
| Weekly downloads | 23826 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:a54bba2167efd65e` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 27 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 11 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 34 |
| `median_days_between_releases` | 0.65 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (30)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `figma_audit_adherence` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `dc7752bff531` |
| `figma_bind_tokens` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f008529c5ae2` |
| `figma_call` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f729d535a899` |
| `figma_capture_screenshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d047b2e5447a` |
| `figma_clone_node` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4676407185d8` |
| `figma_create_child` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4a9e62d4f927` |
| `figma_delete_node` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e62a01e65892` |
| `figma_diagnose` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `535cc9e9f4fb` |
| `figma_enable_toolsets` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `13c702677a62` |
| `figma_execute` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f2c0bf94cada` |
| `figma_get_design_system_summary` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `fa0119a8d742` |
| `figma_get_selection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `9a55aa210afd` |
| `figma_get_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3d70cbe2a620` |
| `figma_get_text_styles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3a4bf3200ff1` |
| `figma_get_variables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `1f88d1f7ea78` |
| `figma_instantiate_component` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `df7573f1c267` |
| `figma_lint_design` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5edda4982c15` |
| `figma_list_open_files` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `456efbbe965e` |
| `figma_move_node` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6abb1ab8d8ee` |
| `figma_navigate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7a4c5d94177e` |
| `figma_reconnect` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5424e23f296c` |
| `figma_rename_node` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `dbc5c242964e` |
| `figma_resize_node` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `948efd67c7d1` |
| `figma_resolve_components` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `32aefdb0eb83` |
| `figma_search_components` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `654644ed8921` |
| `figma_set_fills` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fa0f03f155a6` |
| `figma_set_instance_properties` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `83a3fbffb0c4` |
| `figma_set_layout` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `64ee9bcd779a` |
| `figma_set_strokes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8482287df0cf` |
| `figma_set_text` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0c8aa47873af` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_apply_animation` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_apply_shader` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_export_animation` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_animations` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_code_layers` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_list_shaders` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_manage_animation_styles` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_remove_animation` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_layout` | tool_added |  |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_auto_arrange` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_code_block` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_connector` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_section` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_shape_with_text` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_stickies` | input_schema_changed (schema_other) | additionalProperties loosened; property 'stickies' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_sticky` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_create_table` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figjam_get_board_contents` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_add_component_property` | input_schema_changed (schema_other) | additionalProperties loosened; property 'preferredValues' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_add_mode` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_add_shape_to_slide` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_add_slot_property` | input_schema_changed (schema_other) | additionalProperties loosened; property 'preferredValues' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_add_text_to_slide` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_analyze_component_set` | description_changed | length 1153 -&gt; 1333 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_analyze_component_set` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_append_to_slot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_arrange_component_set` | input_schema_changed (schema_other) | additionalProperties loosened; property 'options' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_audit_component_accessibility` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_audit_design_system_report` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_batch_create_variables` | input_schema_changed (schema_other) | additionalProperties loosened; property 'variables' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_batch_update_variables` | input_schema_changed (schema_other) | additionalProperties loosened; property 'updates' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_blame_node` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_capture_screenshot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_check_design_parity` | input_schema_changed (schema_other) | additionalProperties loosened; property 'codeSpec' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_clone_node` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_child` | input_schema_changed (schema_other) | additionalProperties loosened; property 'properties' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_component_set` | input_schema_changed (schema_other) | additionalProperties loosened; property 'arrangeOptions' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_slide` | input_schema_changed (schema_other) | additionalProperties loosened; property 'col': maximum added; property 'row': maximum added |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_slot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_variable` | description_changed | length 238 -&gt; 264 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_variable` | input_schema_changed (schema_widened) | additionalProperties loosened; property 'resolvedType': enum values added |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_create_variable_collection` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_delete_comment` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_delete_component_property` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_delete_node` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_delete_slide` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_delete_variable` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_delete_variable_collection` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_diagnose` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_diff_versions` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_analyze` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_extract_component` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_extract_tokens` | input_schema_changed (schema_other) | additionalProperties loosened; property 'dtcgDialect' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_scaffold` | input_schema_changed (schema_other) | additionalProperties loosened; property 'dtcgDialect' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_setup_storybook` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_status` | input_schema_changed (schema_other) | additionalProperties loosened; property 'update' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_ds_verify` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_duplicate_slide` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_edit_component_property` | input_schema_changed (schema_other) | additionalProperties loosened; property 'newValue' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_execute` | input_schema_changed (schema_other) | additionalProperties loosened; property 'timeout' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_execute_across_files` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_export_tokens` | input_schema_changed (schema_other) | additionalProperties loosened; property 'dtcgDialect' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_focus_slide` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_generate_changelog` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_generate_component_doc` | input_schema_changed (schema_other) | additionalProperties loosened; property 'codeInfo' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_annotations` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_changes_since_version` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_comments` | description_changed | length 166 -&gt; 473 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_comments` | input_schema_changed (schema_other) | property 'format' added (optional); property 'include_nested' added (optional); property 'limit' added (optional); property 'node_id' added (optional); property 'offset' added (optional); property 'since' added (optional); property 'thread_id' added (optional); additionalProperties loosened; property 'fileUrl' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_component` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_component_details` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_component_for_development` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_component_for_development_deep` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_component_image` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_console_logs` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_design_changes` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_design_system_kit` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_design_system_summary` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_file_at_version` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_file_data` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_file_for_plugin` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_file_versions` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_library_component_by_key` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_library_components` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_library_variables` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_selection` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_slide_content` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_slide_transition` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_slots` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_status` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_styles` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_token_values` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_get_variables` | input_schema_changed (schema_other) | additionalProperties loosened; property 'page': maximum added |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_import_library_variable` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_import_tokens` | description_changed | length 2774 -&gt; 2872 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_import_tokens` | input_schema_changed (schema_other) | additionalProperties loosened; property 'files' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_instantiate_component` | input_schema_changed (schema_other) | additionalProperties loosened; property 'position' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_lint_design` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_move_node` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_navigate` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_post_comment` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_reload_plugin` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_rename_mode` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_rename_node` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_rename_variable` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_reorder_slides` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_reset_slot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_resize_node` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_scan_code_accessibility` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_search_components` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_annotations` | input_schema_changed (schema_other) | additionalProperties loosened; property 'annotations' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_description` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_fills` | description_changed | length 265 -&gt; 290 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_fills` | input_schema_changed (schema_other) | additionalProperties loosened; property 'fills' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_image_fill` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_instance_properties` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_slide_background` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_slide_transition` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_slides_view_mode` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_strokes` | description_changed | length 213 -&gt; 260 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_strokes` | input_schema_changed (schema_other) | additionalProperties loosened; property 'strokes' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_text` | description_changed | length 298 -&gt; 467 |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_set_text` | input_schema_changed (schema_other) | property 'fontVariations' added (optional); property 'textWrapStyle' added (optional); property 'text' no longer required; additionalProperties loosened; property 'text' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_setup_design_tokens` | input_schema_changed (schema_other) | additionalProperties loosened; property 'tokens' changed (annotations/descriptions) |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_skip_slide` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_take_screenshot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_update_variable` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-45 | `1.41.4` → `1.46.0` | `figma_watch_console` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_audit_adherence` | tool_added |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_bind_tokens` | tool_added |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_call` | tool_added |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_enable_toolsets` | tool_added |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_resolve_components` | tool_added |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_auto_arrange` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_code_block` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_connector` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_section` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_shape_with_text` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_stickies` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_sticky` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_create_table` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_get_board_contents` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figjam_get_connections` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_add_component_property` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_add_mode` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_add_shape_to_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_add_slot_property` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_add_text_to_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_analyze_component_set` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_append_to_slot` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_apply_animation` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_apply_shader` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_arrange_component_set` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_audit_component_accessibility` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_audit_design_system_report` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_batch_create_variables` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_batch_update_variables` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_blame_node` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_check_design_parity` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_clear_console` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_component_set` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_slot` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_variable` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_variable_collection` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_comment` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_component_property` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_variable` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_variable_collection` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_diff_versions` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_analyze` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_extract_component` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_extract_tokens` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_scaffold` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_setup_storybook` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_status` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_ds_verify` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_duplicate_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_edit_component_property` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_execute_across_files` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_export_animation` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_export_tokens` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_focus_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_generate_changelog` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_generate_component_doc` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_animations` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_annotation_categories` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_annotations` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_changes_since_version` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_code_layers` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_comments` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_component` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_component_details` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_component_for_development` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_component_for_development_deep` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_component_image` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_console_logs` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_design_changes` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_design_system_kit` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_file_at_version` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_file_data` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_file_for_plugin` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_file_versions` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_focused_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_library_component_by_key` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_library_components` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_library_variables` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_slide_content` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_slide_grid` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_slide_transition` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_slots` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_styles` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_token_values` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_import_library_variable` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_import_tokens` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_list_shaders` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_list_slides` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_manage_animation_styles` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_post_comment` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_reload_plugin` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_remove_animation` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_rename_mode` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_rename_variable` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_reorder_slides` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_reset_slot` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_scan_code_accessibility` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_annotations` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_description` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_image_fill` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_slide_background` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_slide_transition` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_slides_view_mode` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_setup_design_tokens` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_skip_slide` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_take_screenshot` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_update_variable` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_watch_console` | tool_removed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_capture_screenshot` | description_changed | length 735 -&gt; 220 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_capture_screenshot` | input_schema_changed (schema_other) | property 'format' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_capture_screenshot` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_clone_node` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_clone_node` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_child` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_create_child` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_node` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_delete_node` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_diagnose` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_diagnose` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_execute` | description_changed | length 1913 -&gt; 689 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_execute` | input_schema_changed (schema_other) | property 'code' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_execute` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_design_system_summary` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_design_system_summary` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_selection` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_selection` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_status` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_status` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_text_styles` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_text_styles` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_variables` | description_changed | length 855 -&gt; 300 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_variables` | input_schema_changed (schema_other) | property 'parseFromConsole' removed; property 'useConsoleFallback' removed; property 'collection' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_get_variables` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_instantiate_component` | description_changed | length 722 -&gt; 233 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_instantiate_component` | input_schema_changed (schema_other) | property 'componentKey' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_instantiate_component` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_lint_design` | description_changed | length 1493 -&gt; 487 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_lint_design` | input_schema_changed (schema_other) | property 'nodeId' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_lint_design` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_list_open_files` | description_changed | length 306 -&gt; 415 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_list_open_files` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_list_open_files` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_move_node` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_move_node` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_navigate` | description_changed | length 970 -&gt; 336 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_navigate` | input_schema_changed (schema_other) | property 'lock' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_navigate` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_reconnect` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_reconnect` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_rename_node` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_rename_node` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_resize_node` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_resize_node` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_search_components` | description_changed | length 490 -&gt; 203 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_search_components` | input_schema_changed (schema_other) | property 'includePrivate' added (optional); property 'category' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_search_components` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_fills` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_fills` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_instance_properties` | description_changed | length 528 -&gt; 269 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_instance_properties` | input_schema_changed (schema_other) | property 'nodeId' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_instance_properties` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_layout` | input_schema_changed (schema_other) | property 'fileKey' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_layout` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_strokes` | input_schema_changed (schema_other) | schema changed |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_strokes` | annotations_changed |  |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_text` | description_changed | length 467 -&gt; 273 |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_text` | input_schema_changed (schema_other) | property 'fontFamily' changed (annotations/descriptions) |
| week 2026-49 | `1.46.0` → `2.5.0` | `figma_set_text` | annotations_changed |  |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_clone_node` | description_changed | length 75 -&gt; 206 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_clone_node` | input_schema_changed (schema_widened) | property 'parentId' added (optional) |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_execute` | description_changed | length 689 -&gt; 1237 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_execute` | input_schema_changed (schema_widened) | property 'parentId' added (optional) |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_get_design_system_summary` | description_changed | length 288 -&gt; 412 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_get_variables` | input_schema_changed (schema_other) | property 'resolveAliases' changed (annotations/descriptions) |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_instantiate_component` | description_changed | length 233 -&gt; 376 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_instantiate_component` | input_schema_changed (schema_other) | property 'parentId' changed (annotations/descriptions) |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_lint_design` | description_changed | length 487 -&gt; 733 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_resize_node` | description_changed | length 118 -&gt; 391 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_resize_node` | input_schema_changed (schema_widened) | property 'allowSizingChange' added (optional) |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_resolve_components` | description_changed | length 518 -&gt; 549 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_resolve_components` | input_schema_changed (schema_other) | property 'onUnclear' changed (annotations/descriptions) |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_set_instance_properties` | description_changed | length 269 -&gt; 345 |
| week 2026-51 | `2.5.1` → `2.5.2` | `figma_set_text` | description_changed | length 273 -&gt; 394 |


