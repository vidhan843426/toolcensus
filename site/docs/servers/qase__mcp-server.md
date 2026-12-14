# `@qase/mcp-server`

| | |
|---|---|
| Latest observed version | `4.1.1` |
| Status | ok |
| Weekly downloads | 17078 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:ac615484b22626d9` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 59 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 14 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 41 |
| `median_days_between_releases` | 1.06 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (59)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `qase_attachment_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `71542ebbc5c3` |
| `qase_attachment_upload` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `2a2d1d51080e` |
| `qase_case_bulk_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `846fc7fd5623` |
| `qase_case_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `cec4f5563543` |
| `qase_case_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ae221cf3d179` |
| `qase_case_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ea4cee8352a7` |
| `qase_ci_report` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `e0f755ec3271` |
| `qase_configuration_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `903228262adf` |
| `qase_configuration_group_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `a09930de3eff` |
| `qase_custom_field_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `8af0a977d13e` |
| `qase_custom_field_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `12272a22e006` |
| `qase_custom_field_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `87ed32c691ce` |
| `qase_defect_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `81189ac06b7a` |
| `qase_defect_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bb39f2a44071` |
| `qase_defect_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d5ea35dd99b9` |
| `qase_discover_tools` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `bf4e358ac05f` |
| `qase_environment_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `2e5ca2a430ab` |
| `qase_environment_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `44c5ba09608d` |
| `qase_environment_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a9d544e6ae6a` |
| `qase_external_issue_link` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e5d4b3bf24c9` |
| `qase_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `01418fb525c1` |
| `qase_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3801a41a7a4f` |
| `qase_milestone_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `c3f836890698` |
| `qase_milestone_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b74326358161` |
| `qase_milestone_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f1c8d274e428` |
| `qase_plan_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `ac0622953807` |
| `qase_plan_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `441eeddea05c` |
| `qase_plan_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6dc0226aed60` |
| `qase_project_access_grant` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `2088f77a5e3d` |
| `qase_project_access_revoke` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `70887bdb4676` |
| `qase_project_context` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b803aa3391e1` |
| `qase_project_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `af7bbe329e95` |
| `qase_project_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e0e6226ebe6a` |
| `qase_regression_run` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `2487e3c5e3cb` |
| `qase_result_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `5ebb6a28a0f9` |
| `qase_result_record` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `b210cd756d1e` |
| `qase_result_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `2134d73fd155` |
| `qase_review_bulk_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `bab09c9e29cb` |
| `qase_review_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `4b6694dad954` |
| `qase_review_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c60eabcbeee9` |
| `qase_review_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `1f4866ad79b1` |
| `qase_run_complete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f57d7f236c3a` |
| `qase_run_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `12533bac3e79` |
| `qase_run_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bbc77d08c170` |
| `qase_run_publicity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8bca85e5169c` |
| `qase_run_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f8ebef12dedf` |
| `qase_shared_parameter_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `18005b89e133` |
| `qase_shared_parameter_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `95f0271636f0` |
| `qase_shared_parameter_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `810fbf2955f0` |
| `qase_shared_step_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `23435e52f81b` |
| `qase_shared_step_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6300d89486da` |
| `qase_shared_step_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8d75c472ef5d` |
| `qase_suite_create` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `a13e6f18d2ee` |
| `qase_suite_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ceab7fc0dbe7` |
| `qase_suite_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8c1b22876dc6` |
| `qase_tool_help` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b2fcaf9cd074` |
| `qase_triage_defect` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `638fb18f8cf7` |
| `qql_help` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4fec190ed649` |
| `qql_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `5a21c508327c` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_api` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_case_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_custom_field_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_defect_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_environment_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_milestone_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_plan_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_review_list` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_run_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_shared_step_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_suite_upsert` | tool_removed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_ci_report` | annotations_changed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_project_access_grant` | description_changed | length 188 -&gt; 252 |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_result_record` | annotations_changed |  |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_run_delete` | description_changed | length 281 -&gt; 275 |
| week 2026-51 | `3.5.8` → `4.1.1` | `qase_run_publicity` | annotations_changed |  |


