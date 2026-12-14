# `opencode-mcp`

| | |
|---|---|
| Latest observed version | `4.0.0` |
| Status | ok |
| Weekly downloads | 23696 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:5dab2f5f60026f6c` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 67 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 4 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 3 |
| `median_days_between_releases` | 0.38 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (67)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `opencode_agent_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `7683d964b7ac` |
| `opencode_ask` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `cd2691e5a4a1` |
| `opencode_auth_set` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b973c8674035` |
| `opencode_check` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `2e00c32fd86f` |
| `opencode_command_execute` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d25c14308e7d` |
| `opencode_command_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `6726dfc3b5e7` |
| `opencode_config_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f59490ee63d1` |
| `opencode_config_providers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `bd91fafe4555` |
| `opencode_config_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `370f4cfd4bc2` |
| `opencode_context` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d9ac7db447f0` |
| `opencode_conversation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0fd336d46d46` |
| `opencode_events_poll` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `4300c7b1592c` |
| `opencode_file_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `b65423b2805b` |
| `opencode_file_read` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3b5483398a34` |
| `opencode_file_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `bd57448011c7` |
| `opencode_find_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8e4cd78005d9` |
| `opencode_find_text` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `86cd8886251e` |
| `opencode_fire` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a89266e46e86` |
| `opencode_health` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `340746c42258` |
| `opencode_job_cancel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `31e855d812c7` |
| `opencode_job_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `165881572e6d` |
| `opencode_job_input` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e51d085f4b9c` |
| `opencode_job_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `b39cdb1e54e1` |
| `opencode_mcp_add` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `9e2126069134` |
| `opencode_mcp_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `6a5e94b42f55` |
| `opencode_message_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `477c6287027f` |
| `opencode_message_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `953eb2e58e14` |
| `opencode_message_send` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `1a233c5933cd` |
| `opencode_message_send_async` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `886568b4378a` |
| `opencode_path_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `52f916aa29ff` |
| `opencode_permission_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c9cb701c5af2` |
| `opencode_project_current` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `7e2fb602506e` |
| `opencode_project_init` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7d65cfdef5f8` |
| `opencode_project_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `7a4c86525a54` |
| `opencode_provider_auth_methods` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `41bf43203f6b` |
| `opencode_provider_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3fdf378699c6` |
| `opencode_provider_models` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `40157bf18457` |
| `opencode_provider_oauth_authorize` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `068458a86398` |
| `opencode_provider_oauth_callback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e5bfe654f9e8` |
| `opencode_provider_test` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c7af877b2f25` |
| `opencode_question_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `63d4ed54895b` |
| `opencode_question_reject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8a7f2a7c9f6e` |
| `opencode_question_reply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ae377043e0de` |
| `opencode_reply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `398109571375` |
| `opencode_review_changes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `aabf8945b703` |
| `opencode_run` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `54fdc9e3d2df` |
| `opencode_session_abort` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0ab106cba287` |
| `opencode_session_children` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e27e53529738` |
| `opencode_session_create` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c67dc055bf6c` |
| `opencode_session_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `1c1878398505` |
| `opencode_session_diff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ec9d1b53436e` |
| `opencode_session_fork` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `1fef54548b13` |
| `opencode_session_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a0f0ec980527` |
| `opencode_session_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ee6bf78a2f35` |
| `opencode_session_permission` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `dab5444baaca` |
| `opencode_session_revert` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c66942c513ee` |
| `opencode_session_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `56bfd02e52d9` |
| `opencode_session_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `cf383fb8ecb7` |
| `opencode_session_summarize` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `45bbf3d2a655` |
| `opencode_session_unrevert` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `353f307fee97` |
| `opencode_session_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f59e42f19878` |
| `opencode_sessions_overview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `9cf7be826d09` |
| `opencode_setup` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `82dad8b8f132` |
| `opencode_shell_execute` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b1fc61e895ab` |
| `opencode_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `32a5aa18e5b2` |
| `opencode_vcs_info` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `101f25290b09` |
| `opencode_wait` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5164a4270f59` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_find_symbol` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_formatter_status` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_instance_dispose` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_log` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_lsp_status` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_init` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_share` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_todo` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_unshare` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tool_ids` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tool_list` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_append_prompt` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_clear_prompt` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_execute_command` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_open_help` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_open_models` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_open_sessions` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_open_themes` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_show_toast` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_tui_submit_prompt` | tool_removed |  |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_ask` | description_changed | length 158 -&gt; 188 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_ask` | input_schema_changed (schema_narrowed) | property 'format' removed; property 'system' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_auth_set` | description_changed | length 125 -&gt; 119 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_auth_set` | input_schema_changed (schema_other) | property 'label' added (optional); property 'type' removed; property 'key' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_check` | description_changed | length 201 -&gt; 186 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_command_execute` | description_changed | length 63 -&gt; 58 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_command_execute` | input_schema_changed (schema_other) | property 'agent' removed; property 'modelID' removed; property 'providerID' removed; property 'variant' removed; property 'arguments' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_config_providers` | description_changed | length 54 -&gt; 51 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_config_update` | description_changed | length 86 -&gt; 141 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_config_update` | input_schema_changed (schema_other) | property 'config' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_context` | description_changed | length 161 -&gt; 168 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_file_list` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_file_read` | description_changed | length 26 -&gt; 55 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_file_read` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_file_status` | description_changed | length 74 -&gt; 68 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_find_file` | description_changed | length 48 -&gt; 34 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_find_file` | input_schema_changed (schema_narrowed) | property 'searchDirectory' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_find_text` | description_changed | length 114 -&gt; 128 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_find_text` | input_schema_changed (schema_other) | property 'pattern' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_fire` | input_schema_changed (schema_narrowed) | property 'format' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_health` | description_changed | length 31 -&gt; 44 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_mcp_add` | description_changed | length 41 -&gt; 53 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_mcp_add` | input_schema_changed (schema_other) | property 'config' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_message_list` | description_changed | length 78 -&gt; 93 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_message_send` | description_changed | length 120 -&gt; 189 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_message_send` | input_schema_changed (schema_other) | property 'timeoutMs' added (optional); property 'format' removed; property 'noReply' removed; property 'system' removed; property 'modelID' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_message_send_async` | input_schema_changed (schema_other) | property 'format' removed; property 'modelID' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_path_get` | description_changed | length 51 -&gt; 59 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_auth_methods` | description_changed | length 54 -&gt; 143 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_list` | description_changed | length 155 -&gt; 147 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_oauth_authorize` | description_changed | length 40 -&gt; 54 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_oauth_authorize` | input_schema_changed (schema_other) | property 'methodID' added (optional); property 'inputs' removed; property 'method' removed; property 'providerId' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_oauth_callback` | description_changed | length 36 -&gt; 80 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_oauth_callback` | input_schema_changed (schema_other) | property 'code' added (optional); property 'attemptID' added (required); property 'callbackData' removed; property 'providerId' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_provider_test` | input_schema_changed (schema_narrowed) | property 'format' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_question_list` | description_changed | length 66 -&gt; 62 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_question_reject` | description_changed | length 46 -&gt; 43 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_question_reject` | input_schema_changed (schema_widened) | property 'sessionId' added (optional) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_question_reply` | description_changed | length 99 -&gt; 79 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_question_reply` | input_schema_changed (schema_other) | property 'sessionId' added (optional); property 'answer' added (required); property 'answers' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_reply` | description_changed | length 138 -&gt; 162 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_reply` | input_schema_changed (schema_narrowed) | property 'format' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_review_changes` | input_schema_changed (schema_other) | property 'messageID' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_run` | input_schema_changed (schema_narrowed) | property 'format' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_abort` | description_changed | length 23 -&gt; 27 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_abort` | input_schema_changed (schema_other) | property 'resume' added (optional); property 'id' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_create` | description_changed | length 91 -&gt; 77 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_create` | input_schema_changed (schema_widened) | property 'agent' added (optional); property 'modelID' added (optional); property 'providerID' added (optional) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_fork` | input_schema_changed (schema_other) | property 'messageID' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_permission` | input_schema_changed (schema_widened) | property 'message' added (optional) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_revert` | description_changed | length 29 -&gt; 70 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_revert` | input_schema_changed (schema_other) | property 'files' added (optional); property 'partID' removed; property 'messageID' changed (annotations/descriptions) |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_status` | description_changed | length 49 -&gt; 57 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_summarize` | description_changed | length 113 -&gt; 99 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_summarize` | input_schema_changed (schema_narrowed) | property 'modelID' removed; property 'providerID' removed; property 'variant' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_session_unrevert` | description_changed | length 42 -&gt; 56 |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_shell_execute` | input_schema_changed (schema_narrowed) | property 'agent' removed; property 'modelID' removed; property 'providerID' removed |
| week 2026-51 | `3.1.0` → `4.0.0` | `opencode_vcs_info` | description_changed | length 79 -&gt; 75 |


