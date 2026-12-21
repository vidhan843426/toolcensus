# `@transcend-io/mcp`

| | |
|---|---|
| Latest observed version | `2.6.8` |
| Status | ok |
| Weekly downloads | 30067 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:7142d1e5525c249c` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 116 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 16 |
| `maintainer_count` | 9 |
| `releases_last_90d` | 31 |
| `median_days_between_releases` | 0.8 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (133)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `admin_get_current_user` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5264779bc9cd` |
| `admin_get_organization` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `49bb61f5e7f7` |
| `admin_list_action_item_collections` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `81e8090d4baa` |
| `admin_list_action_items` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3d78c7100e49` |
| `admin_list_api_keys` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `444b3b958037` |
| `admin_list_scopes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ea3c2b68ebb7` |
| `admin_list_teams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `71be0b9059c3` |
| `admin_list_users` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `0c3c2add4500` |
| `admin_test_connection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5d7db5247f49` |
| `admin_write_action_item_collections` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `77f226bde25c` |
| `admin_write_action_items` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3b556493ba18` |
| `admin_write_teams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `916bddf8b8d4` |
| `assessments_add_section` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fcbc5622633e` |
| `assessments_answer_question` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e0645dfcb49e` |
| `assessments_create` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `df14116f1525` |
| `assessments_create_group` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `86bde46c7a55` |
| `assessments_create_template` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `5831a09e64f5` |
| `assessments_export_template` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bf215a94f20b` |
| `assessments_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f4f127d6a047` |
| `assessments_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `e436f5d6b37b` |
| `assessments_list_comments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a1c4931b1070` |
| `assessments_list_groups` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `74909d541f46` |
| `assessments_list_templates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `699c4865685a` |
| `assessments_prefill` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6da97fd6138e` |
| `assessments_submit_response` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `807452e6dc11` |
| `assessments_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f93aa4d7571d` |
| `assessments_update_assignees` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4e66913d2495` |
| `assessments_write_comment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d40027da89ce` |
| `config_diff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c37d8e72c33c` |
| `config_get_schema` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ec6b274397de` |
| `config_preview_push` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `eda10f8d8b30` |
| `config_pull` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `5e946804121b` |
| `config_push` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b8e72dae8b5d` |
| `consent_bulk_triage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `662242fff905` |
| `consent_cookie_triage_review_app` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0227d1081b0d` |
| `consent_deploy_bundle` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7ab3b8b71c79` |
| `consent_get_aggregate_analytics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7c48081523b2` |
| `consent_get_analytics_data` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f5f558bd7ad1` |
| `consent_get_inventory_stats` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `8cdda35d5ef8` |
| `consent_get_preferences` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `5c25b9913586` |
| `consent_get_timeseries_analytics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `31912d5f7c83` |
| `consent_list_airgap_bundles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `171a78faa07c` |
| `consent_list_cookies` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `40c8fe191fc1` |
| `consent_list_data_flows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fd23f121c267` |
| `consent_list_purposes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `e60201474aef` |
| `consent_list_regimes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `205b9f38f324` |
| `consent_list_roc_records` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3b349af03290` |
| `consent_list_sites` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d20c3570cd68` |
| `consent_preview_deploy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `667c36425ae4` |
| `consent_update_cookies` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e6f250f7efc5` |
| `consent_update_data_flows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `257c95efdddd` |
| `consent_write_consent_manager` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `dd87f6acadb1` |
| `consent_write_purposes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e91de711f388` |
| `consent_write_sites` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fd6c57d2fd97` |
| `custom_functions_get_code` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0ddc5589d5ec` |
| `custom_functions_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `8a840ce56f95` |
| `custom_functions_promote_version` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `35ef25152786` |
| `custom_functions_test_run` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `21a860a7d147` |
| `custom_functions_upsert` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `986fc729d147` |
| `discovery_classify_text` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f06a59370fe9` |
| `discovery_list_plugins` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d2326801fbf5` |
| `discovery_list_results` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `e5032c68ca1f` |
| `discovery_list_scans` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `89e6da1e3cd1` |
| `discovery_ner_extract` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f95aaafd161d` |
| `discovery_write_results` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7ddebe11dc54` |
| `docs_fetch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f8c49d170304` |
| `docs_integration_lookup` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d496e129a102` |
| `docs_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `20b1acfe5488` |
| `dsr_analyze` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `1e9dcd0cd2bd` |
| `dsr_cancel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a40644037af3` |
| `dsr_enrich_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bd08ff6ba488` |
| `dsr_get_details` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f751014b39f2` |
| `dsr_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `8de63a2a14c4` |
| `dsr_list_actions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `99f3ca67abab` |
| `dsr_list_enrichers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c2903828e047` |
| `dsr_list_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c85a3ccc5b2b` |
| `dsr_list_pending_requests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `45279d2a5efd` |
| `dsr_list_request_data_silos` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ba881f92a9d1` |
| `dsr_poll_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0fd3dee57f67` |
| `dsr_submit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `29e3b2d3286e` |
| `dsr_write_actions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `5a874a7f31c7` |
| `dsr_write_enrichers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `97466d86c0a9` |
| `inventory_analyze` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `fcef9fad6bb9` |
| `inventory_get_data_silo` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `12b629aa0ab4` |
| `inventory_list_business_entities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `138086836f0c` |
| `inventory_list_catalog_integrations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `75418dcb76f9` |
| `inventory_list_categories` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d9b9b1ab6ccc` |
| `inventory_list_custom_fields` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `e4ea44b43c8b` |
| `inventory_list_data_points` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `e75b7e0e83df` |
| `inventory_list_data_silos` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `a3971d9c260d` |
| `inventory_list_data_subjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f601bc35ac13` |
| `inventory_list_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `15f2f2f1d332` |
| `inventory_list_processing_activities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `10af5839fd8d` |
| `inventory_list_processing_purposes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `55ab95c232df` |
| `inventory_list_sub_data_points` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `eca5ace0e805` |
| `inventory_list_vendors` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `21416c271b51` |
| `inventory_update_or_create_data_point` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f7be82bfb910` |
| `inventory_write_business_entities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `21df8b4e14ed` |
| `inventory_write_category` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `afdf98a74832` |
| `inventory_write_custom_fields` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3ba8ccafdb8f` |
| `inventory_write_data_silo` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3724659234a5` |
| `inventory_write_data_subjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `101609da904b` |
| `inventory_write_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `159612b907e5` |
| `inventory_write_processing_activities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `14b962c0aa8a` |
| `inventory_write_processing_purpose` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `1b0e83f77228` |
| `inventory_write_vendor` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c209a548f432` |
| `policy_get_templates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `82dcf0cd13fe` |
| `policy_list_bundles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d47e41386313` |
| `policy_publish` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `44bc23725a55` |
| `policy_set_live` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7aeca9346d9d` |
| `preferences_append_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d3a8aef24126` |
| `preferences_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `779578c58d60` |
| `preferences_delete_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4f82df558dd4` |
| `preferences_list_option_values` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `461622ddefbe` |
| `preferences_list_partitions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `6db3e3ed2bf7` |
| `preferences_list_workflow_configs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f1e7569feaa9` |
| `preferences_query` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a05a231c9ee1` |
| `preferences_update_identifiers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `9be12354318b` |
| `preferences_upsert` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bb2659f51eb3` |
| `preferences_write_option_values` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b28187acb16c` |
| `preferences_write_partitions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `44cc26faf67d` |
| `preferences_write_workflow_configs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `43e0e0aed0e7` |
| `privacy_center_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ba56d0d9de1d` |
| `privacy_center_list_intl_messages` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `bc242eb23213` |
| `privacy_center_list_policies` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f2a6e5cdf35f` |
| `privacy_center_write` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `69a138522740` |
| `privacy_center_write_intl_messages` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `926e8f233e83` |
| `privacy_center_write_policies` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `114b9b85cabd` |
| `workflows_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5924b09fa167` |
| `workflows_list_email_templates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c3be584ca957` |
| `workflows_update_config` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6e363e1086b1` |
| `workflows_write_configs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fa13b9244728` |
| `workflows_write_email_templates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f8f56898c85d` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-50 | `2.6.0` → `2.6.0` | `consent_list_cookies` | input_schema_changed (schema_widened) | property 'orderField': enum values added |
| week 2026-50 | `2.6.0` → `2.6.0` | `consent_list_data_flows` | input_schema_changed (schema_widened) | property 'orderField': enum values added |
| week 2026-50 | `2.6.0` → `2.6.0` | `inventory_update_or_create_data_point` | input_schema_changed (schema_other) | property 'subDataPoints' changed (annotations/descriptions) |
| week 2026-52 | `2.6.2` → `2.6.8` | `config_get_schema` | input_schema_changed (schema_other) | property 'resources' changed (annotations/descriptions) |
| week 2026-52 | `2.6.2` → `2.6.8` | `config_push` | description_changed | length 383 -&gt; 361 |
| week 2026-52 | `2.6.2` → `2.6.8` | `consent_write_consent_manager` | description_changed | length 278 -&gt; 201 |
| week 2026-52 | `2.6.2` → `2.6.8` | `consent_write_consent_manager` | input_schema_changed (schema_other) | property 'consentManager' changed (annotations/descriptions) |
| week 2026-52 | `2.6.2` → `2.6.8` | `inventory_write_custom_fields` | input_schema_changed (schema_other) | property 'attributes' changed (annotations/descriptions) |
| week 2026-52 | `2.6.2` → `2.6.8` | `privacy_center_write_intl_messages` | input_schema_changed (schema_other) | property 'messages' changed (annotations/descriptions) |


