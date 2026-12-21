# `@sellable/mcp`

| | |
|---|---|
| Latest observed version | `0.1.1203` |
| Status | ok |
| Weekly downloads | 13292 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:caf546f732f57c2c` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider adding a `repository` field pointing at the public source repository.
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 194 of 230 tools.
    - Consider `additionalProperties: false` on the input schema of 60 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 2 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 311 |
| `median_days_between_releases` | 0.03 |
| `repo_linked` | False |
| `registry_listed` | False |



## Tools (230)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `add_column` | — | yes | no | `a28264612e5e` |
| `add_on_demand_leads` | — | yes | no | `31e8ba0f6137` |
| `add_rubric_item` | — | yes | yes | `b28c57d930f2` |
| `add_teammate` | — | yes | yes | `48b2c47250fa` |
| `add_to_comment_campaign` | — | yes | no | `5dff700a39f8` |
| `add_to_connection_campaign` | — | yes | no | `2a6d5933567d` |
| `add_to_inmail_campaign` | — | yes | no | `cc2c94a0221b` |
| `add_to_post_campaign` | — | yes | no | `9cdc15770876` |
| `add_workspace_regression` | — | yes | yes | `967e6610623b` |
| `adjust_sender_limits` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0b90eacd0c9e` |
| `archive_campaign` | — | yes | yes | `27a2229abec9` |
| `attach_recommended_sequence` | — | yes | no | `4a70f62c993e` |
| `attach_sequence` | — | yes | no | `b492eca104ae` |
| `bootstrap_create_campaign` | — | no | yes | `46b1b35cca0e` |
| `bootstrap_engage` | — | no | yes | `72fb12aa48ba` |
| `bootstrap_engage_multi` | — | no | yes | `885831799cf8` |
| `bootstrap_find_leads` | — | yes | yes | `0a6eed00db79` |
| `bulk_enrich_with_prospeo` | — | yes | no | `06e8d91ab72c` |
| `calculate_linkedin_hook_preview` | — | no | yes | `4ac964771bdc` |
| `cancel_campaign_message_preparation` | — | no | yes | `2242b1155b8b` |
| `cancel_find_leads` | — | yes | yes | `4e162bd15ccb` |
| `cancel_lead_import` | — | yes | no | `9042298b70a8` |
| `capture_post_idea` | — | yes | yes | `b537776590f6` |
| `check_inbox_reply_eligibility` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `6c5240bfa6b9` |
| `check_rubric` | — | yes | yes | `7028b47999fe` |
| `commit_blueprint` | — | yes | no | `c669b4c3831f` |
| `complete_sender_research` | — | no | yes | `e02054d8289f` |
| `confirm_harvest_job_companies` | — | yes | yes | `2935a269eb89` |
| `confirm_lead_list` | — | yes | no | `1410ec55a629` |
| `confirm_prospeo_company_accounts` | — | yes | no | `473278443f5b` |
| `copy_sender_config` | — | yes | yes | `e3c483a6be76` |
| `create_campaign` | — | no | no | `bf387d047ffc` |
| `create_campaign_experiment` | — | yes | yes | `44dd7ac10149` |
| `create_on_demand_campaign` | — | yes | no | `86c153edbf5e` |
| `create_on_demand_table` | — | yes | no | `286f07a97fd9` |
| `create_table` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6499247b7254` |
| `create_workflow_table` | — | yes | no | `8fb4f39c995a` |
| `create_workspace` | — | yes | yes | `58ee4fd1a4e0` |
| `customer_program` | — | yes | yes | `d9f2f5288a76` |
| `decide_agent_endpoint_proposal` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `392013c075a6` |
| `decide_dream_proposal` | — | yes | yes | `cd8e86018dc1` |
| `delete_battle_card` | — | yes | yes | `fe33a2cc7bfa` |
| `delete_column` | — | yes | yes | `e05bbb302fd1` |
| `delete_rubric_item` | — | yes | yes | `ca77b6928454` |
| `draft_rubrics` | — | yes | yes | `8a4e426a5cef` |
| `duplicate_campaign` | — | yes | yes | `6fa2d3af74ce` |
| `enrich_with_prospeo` | — | no | no | `25e5a48003ff` |
| `export_table_csv` | — | yes | yes | `86b6d7395df6` |
| `export_workspace_csv` | — | no | yes | `464193fabc41` |
| `fetch_company` | — | yes | no | `72b1539bc411` |
| `fetch_company_posts` | — | yes | no | `e96c0586c5b6` |
| `fetch_linkedin_posts` | — | yes | no | `41e9a8f0de4f` |
| `fetch_linkedin_profile` | — | yes | no | `612e9fd11971` |
| `fetch_post_engagers` | — | yes | no | `cec0a5894e19` |
| `fill_campaign_horizon` | — | yes | yes | `edc02d1b2975` |
| `get_active_workspace` | — | no | yes | `c0c4dfd15cb7` |
| `get_agent_endpoint_run` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2e0382b0589c` |
| `get_agent_soul` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `35c898b56fa5` |
| `get_auth_status` | — | no | yes | `d64b07518b87` |
| `get_billing` | — | no | yes | `617922902e08` |
| `get_campaign` | — | yes | no | `1e4bfa8712ba` |
| `get_campaign_context` | — | yes | yes | `fe7bdf34dc63` |
| `get_campaign_framework` | — | no | yes | `fbac614e6d3d` |
| `get_campaign_message_preparation_status` | — | no | yes | `48e27787b622` |
| `get_campaign_messages_preview` | — | yes | yes | `c46fd3facefc` |
| `get_campaign_navigation_state` | — | yes | yes | `222ee82cfce2` |
| `get_campaign_refill_state` | — | yes | yes | `29fa045e732f` |
| `get_campaign_table_schema` | — | no | yes | `46a39cb9e686` |
| `get_campaign_waterfall` | — | no | yes | `874c97dc7002` |
| `get_campaigns` | — | no | no | `0b6365d8ee1c` |
| `get_column_schema` | — | no | yes | `f82a6d39ead2` |
| `get_company_info` | — | no | yes | `9e13337888e9` |
| `get_engage_memory` | — | no | yes | `25e5e4605421` |
| `get_engage_state` | — | no | yes | `bfded95f634d` |
| `get_engaged_posts` | — | yes | no | `ffbc33f213f4` |
| `get_find_leads_run` | — | yes | yes | `39235ba89d4e` |
| `get_follow_up_settings` | — | no | yes | `d4bd5366be33` |
| `get_inbox_thread` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `850e3fe47487` |
| `get_integration_connection_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `7b6cfa2308c3` |
| `get_linkedin_profile` | — | yes | no | `6e474496bc91` |
| `get_or_create_direct_campaign_table` | — | yes | no | `80b6206d70dd` |
| `get_outbound_learnings` | — | no | yes | `1cf50d060aec` |
| `get_post_draft` | — | yes | yes | `7286455f0202` |
| `get_post_find_leads_scout_registry` | — | no | yes | `0b1312b9a113` |
| `get_post_idea` | — | yes | yes | `fd7e0aba4db8` |
| `get_prospeo_credits` | — | no | no | `c272536b17a8` |
| `get_provider_prompt` | — | yes | no | `2204a88a1583` |
| `get_published_post` | — | yes | yes | `0456c67f2682` |
| `get_refill_target_plan` | — | no | yes | `3b43837e68ed` |
| `get_rows` | — | yes | no | `6da2e34b0105` |
| `get_rows_minimal` | — | yes | no | `5293d5eb5d05` |
| `get_runtime_identity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `44d72fcd1675` |
| `get_scheduler_fill_capacity` | — | yes | yes | `327c012f02bd` |
| `get_sender` | — | yes | yes | `0f72bcbe096e` |
| `get_sender_routing` | — | no | yes | `b49fc9ed072c` |
| `get_source_scout_registry` | — | no | yes | `43a28be1cfa5` |
| `get_subskill_asset` | — | yes | yes | `64ed764ec4f4` |
| `get_subskill_prompt` | — | yes | yes | `dcc10f4f0038` |
| `get_table_rows` | — | yes | no | `eb0cd0b6c2ec` |
| `get_user_posts` | — | yes | no | `fd51d7cd1ef2` |
| `get_workspace` | — | yes | yes | `f040378f2b67` |
| `import_leads` | — | no | yes | `8927f266ac63` |
| `import_leads_to_experiment` | — | yes | yes | `7ac1b1f5d971` |
| `init_on_demand_sequence` | — | yes | no | `1085a3d32d73` |
| `integrations_call_tool` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `86b60343ac9e` |
| `integrations_describe_tool` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `03f5aefcb511` |
| `integrations_list_tools` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `f987176be17d` |
| `list_agent_endpoint_runs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c5cfa4874ecb` |
| `list_agent_endpoints` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `f554160028a2` |
| `list_battle_cards` | — | no | yes | `27ac7e88dfa9` |
| `list_campaign_experiments` | — | no | yes | `5d43a8a2c503` |
| `list_column_types` | — | no | yes | `be5c3959cf82` |
| `list_dnc_entries` | — | no | no | `6b8e22ca8aed` |
| `list_dream_proposals` | — | no | yes | `a54b3fdda1b8` |
| `list_post_draft_iterations` | — | yes | yes | `88856e61d9d0` |
| `list_post_drafts` | — | no | yes | `3a5f770f5b2f` |
| `list_post_ideas` | — | no | yes | `866ded00448b` |
| `list_published_posts` | — | no | yes | `a424835a0426` |
| `list_senders` | — | no | yes | `16fa5518ef3b` |
| `list_subskill_prompts` | — | no | yes | `4d131b197fd9` |
| `list_tables` | — | no | yes | `1fe3936aa26f` |
| `list_workspace_regressions` | — | no | yes | `f33900ee96a4` |
| `list_workspaces` | — | no | yes | `7362a5070f00` |
| `load_csv_dnc_entries` | — | no | no | `fe7a8ed4b529` |
| `load_csv_domains` | — | yes | no | `5c8aeadd7066` |
| `load_csv_linkedin_leads` | — | yes | no | `2c314f7b3316` |
| `lookup_sales_nav_filter` | — | yes | no | `28b67a5a4374` |
| `mark_post_published` | — | yes | yes | `ecbab16e58b6` |
| `migrate_flat_configs` | — | yes | yes | `888c7d17e1ca` |
| `opportunity_sequence_enroll` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2273e022e277` |
| `opportunity_sequence_next_page` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `2713edbd1a8f` |
| `opportunity_sequence_record` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `021a84ccb69b` |
| `pause_campaign` | — | yes | no | `9c818774520f` |
| `pause_direct_campaign` | — | yes | no | `694075ff35be` |
| `pause_on_demand_campaign` | — | yes | no | `38ecf2b1f031` |
| `preflight_find_leads_provider` | — | yes | yes | `80a81bb91811` |
| `prepare_campaign_ab_test` | — | yes | yes | `5bc08ab12770` |
| `preview_conversation_opener` | — | yes | yes | `2d1a01e734e7` |
| `publish_agent_endpoint` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1c37c2c02194` |
| `publish_campaign_page` | — | yes | yes | `c09b89487a9b` |
| `publish_pre_call_brief` | — | yes | yes | `e1c2db9142ea` |
| `queue_campaign_cells` | — | yes | yes | `8b7b2f62fa0e` |
| `queue_cells` | — | yes | no | `b87a6efbaedc` |
| `read_slack_history` | — | no | yes | `c7718accc1f0` |
| `record_campaign_review_batch` | — | yes | yes | `05322979c537` |
| `record_engage_proven_search` | — | yes | yes | `3bc3124d03e6` |
| `refill_sends` | — | no | yes | `14c5526c2388` |
| `refill_v3_advance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ec061063a29d` |
| `refill_v3_continue` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3d1027911e8d` |
| `refill_v3_edit_selected_campaign` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f31391b944ae` |
| `refill_v3_fill_ready` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `82d87abcda45` |
| `refill_v3_world_state` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1b215edb4e56` |
| `refresh_paid_inmail_credits` | — | yes | yes | `376a52060a85` |
| `refresh_sender_engagement` | — | yes | yes | `9f2c5a30d538` |
| `reissue_find_leads_watch_link` | — | yes | yes | `429afb74f7f3` |
| `render_first_campaign_message` | — | yes | yes | `31c10aee64b4` |
| `render_linkedin_post_preview` | — | no | yes | `4de1aa69d652` |
| `reorder_columns` | — | yes | yes | `235096970596` |
| `report_agent_issue` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `172c87ff67be` |
| `resolve_campaign_fill_route` | — | yes | yes | `bbbc8fad2f0c` |
| `revise_message_template_and_rerun` | — | yes | yes | `fbb5032d69d1` |
| `rotate_agent_endpoint_key` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0d50b228c87f` |
| `run_daily_dream_capture` | — | no | yes | `56bb64891d83` |
| `run_scheduler_sweep` | — | yes | yes | `dfa376fbcf71` |
| `run_workspace_regression_check` | — | no | yes | `ccc2fa865dc4` |
| `save_domain_filters` | — | no | no | `78af17d0ec3a` |
| `save_hook_research` | — | no | yes | `f8bea6457e69` |
| `save_learned_reply_rules` | — | yes | yes | `178ce71a9c69` |
| `save_post_draft` | — | yes | yes | `f4890a5b7de6` |
| `save_rubrics` | — | yes | yes | `61b76113a4ca` |
| `search_apollo` | — | no | no | `b450d9febfa5` |
| `search_available_integrations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ace9eeff391d` |
| `search_engagement_posts` | — | yes | yes | `797365ac7167` |
| `search_harvest_jobs` | — | no | yes | `3f6092f76d2b` |
| `search_inbox_threads` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `3ab783a5b687` |
| `search_prospeo` | — | yes | no | `49d1a6123fa5` |
| `search_prospeo_companies` | — | no | no | `d717ed1961e6` |
| `search_sales_nav` | — | yes | no | `95c7071f9df6` |
| `search_signals` | — | no | no | `3b3334e7f0f7` |
| `search_subskill_prompts` | — | yes | yes | `2dcd2b7511dc` |
| `search_workspace_brain` | — | yes | yes | `876ba7ccd4de` |
| `select_campaign_cells` | — | yes | yes | `922ab0167b4a` |
| `select_necessary_rubrics` | — | yes | yes | `07d01104abaa` |
| `select_promising_posts` | — | yes | no | `c2329297b97d` |
| `send_inbox_draft` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6583d5a448cd` |
| `send_inbox_manual_reply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3f28704b202b` |
| `set_active_workspace` | — | yes | yes | `84b977dc046a` |
| `set_campaign_waterfall_order` | — | yes | yes | `567220bd4e5c` |
| `set_company_info` | — | no | yes | `9697d7821dca` |
| `set_engage_state` | — | no | yes | `b4847e9e52e9` |
| `set_engage_style_guide` | — | yes | yes | `9769903d1ad8` |
| `set_follow_up_settings` | — | no | yes | `49737c7f04da` |
| `set_headline_icp_criteria` | — | yes | no | `487343cb69f8` |
| `set_sender_calendar_link` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a085eb8d4278` |
| `set_sender_context` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3db237e4b30f` |
| `set_sender_routing` | — | no | yes | `25727931ad1c` |
| `setup_evergreen_campaigns` | — | no | yes | `8f30a00e4a56` |
| `snapshot_workspace_brain` | — | no | yes | `25b04adf4d9c` |
| `start_campaign` | — | yes | no | `0a3bc5063a02` |
| `start_campaign_message_preparation` | — | yes | yes | `4873f38d1c26` |
| `start_cli_login` | — | yes | yes | `5fa4f3492902` |
| `start_direct_campaign` | — | yes | no | `48e144c2b54a` |
| `start_integration_connection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a5ec520951de` |
| `start_on_demand_campaign` | — | yes | no | `09eccc607968` |
| `stop_agent_endpoint_run` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `149235211649` |
| `update_agent_soul` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fcfec0fabdb7` |
| `update_campaign` | — | yes | no | `bedfafaf29c8` |
| `update_campaign_brief` | — | yes | no | `a01e56077f43` |
| `update_campaign_experiment` | — | yes | yes | `b620f48adf1b` |
| `update_cell` | — | yes | no | `bb38db882b22` |
| `update_column` | — | yes | yes | `04a20bc7bc7d` |
| `update_find_leads_run` | — | yes | yes | `ecb5d73c729e` |
| `update_inbox_draft` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `133bbe0bfeb2` |
| `update_inbox_thread_followups` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `463ad5d1962e` |
| `update_post_draft` | — | yes | yes | `bac40415bf83` |
| `update_published_post_metrics` | — | yes | yes | `d951dbf9fcb1` |
| `update_rubric_item` | — | yes | yes | `06b3d647bb65` |
| `upload_post_media` | — | yes | no | `510cc0bfe94c` |
| `upsert_battle_card` | — | no | yes | `d4f6885b4280` |
| `upsert_engage_tracked_person` | — | yes | yes | `6c7a21aaab3b` |
| `upsert_rubric` | — | yes | no | `6c2093ca8cdc` |
| `validate_campaign1_kickoff_handoff` | — | yes | yes | `b6d4486e97ca` |
| `verify_table_row` | — | yes | no | `22c802fffe7c` |
| `wait_for_campaign_processing` | — | no | yes | `bcc73f37c220` |
| `wait_for_campaign_table_ready` | — | yes | yes | `d19cc9401324` |
| `wait_for_cli_login` | — | yes | yes | `d1132bd15c67` |
| `wait_for_find_leads_run` | — | yes | yes | `0ca97601c71e` |
| `wait_for_lead_list_ready` | — | no | yes | `71a7c648d7cf` |
| `wait_for_rubric_results` | — | no | yes | `b7c9d45409f1` |
| `write_with_claude` | — | no | yes | `91e9a19a72fa` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-51 | `0.1.1141` → `0.1.1184` | `add_workspace_regression` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `adjust_sender_limits` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `create_campaign_experiment` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `decide_dream_proposal` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `delete_battle_card` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_follow_up_settings` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `import_leads_to_experiment` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `list_battle_cards` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `list_campaign_experiments` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `list_dream_proposals` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `list_workspace_regressions` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `run_daily_dream_capture` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `run_workspace_regression_check` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `search_workspace_brain` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `set_follow_up_settings` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `snapshot_workspace_brain` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `update_campaign_experiment` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `update_inbox_thread_followups` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `upsert_battle_card` | tool_added |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `attach_recommended_sequence` | description_changed | length 1122 -&gt; 1278 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `attach_sequence` | description_changed | length 549 -&gt; 716 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `attach_sequence` | input_schema_changed (schema_widened) | property 'templateRef': enum values added |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `check_inbox_reply_eligibility` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `create_campaign` | input_schema_changed (schema_other) | property 'experimentArmKey' added (optional); property 'experimentId' added (optional); property 'experimentWeight' added (optional); property 'operatorProvenance' added (optional); property 'conversationAskedByCustomer' changed (annotations/descriptions) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `create_table` | input_schema_changed (schema_other) | property 'columns' changed (annotations/descriptions) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `customer_program` | description_changed | length 4237 -&gt; 4817 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `customer_program` | input_schema_changed (schema_other) | property 'context' changed (annotations/descriptions) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_campaign` | description_changed | length 333 -&gt; 548 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_campaign_table_schema` | description_changed | length 179 -&gt; 242 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_inbox_thread` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_sender` | description_changed | length 451 -&gt; 788 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_subskill_asset` | input_schema_changed (schema_widened) | property 'subskillName': enum values added |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `get_subskill_prompt` | input_schema_changed (schema_widened) | property 'subskillName': enum values added |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `import_leads` | input_schema_changed (schema_widened) | property 'maxCandidatesToScreen' added (optional); property 'openProfileFilter' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `prepare_campaign_ab_test` | description_changed | length 468 -&gt; 673 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `prepare_campaign_ab_test` | input_schema_changed (schema_other) | property 'extraVariants' added (optional); property 'linkCampaignIds' added (optional); property 'variantACampaignBrief' added (optional); property 'variantAMessageTemplate' added (optional); property 'variantCampaignBrief' added (optional); property 'variantMessageTemplate' added (optional); property 'variantBriefDelta' no longer required; property 'variantName' no longer required; property 'var… |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `publish_campaign_page` | input_schema_changed (schema_other) | property 'page' changed (annotations/descriptions) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `queue_campaign_cells` | description_changed | length 2404 -&gt; 2527 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_advance` | description_changed | length 1721 -&gt; 2354 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_advance` | output_schema_changed |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_continue` | description_changed | length 1261 -&gt; 1582 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_continue` | output_schema_changed |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_fill_ready` | output_schema_changed |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_world_state` | description_changed | length 991 -&gt; 996 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `refill_v3_world_state` | output_schema_changed |  |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `render_first_campaign_message` | input_schema_changed (schema_other) | property 'approach' changed (annotations/descriptions) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `search_inbox_threads` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `send_inbox_draft` | input_schema_changed (schema_widened) | property 'splitParagraphs' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `send_inbox_manual_reply` | input_schema_changed (schema_widened) | property 'splitParagraphs' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `update_campaign` | description_changed | length 346 -&gt; 572 |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `update_campaign` | input_schema_changed (schema_other) | property 'customWriterEndpointAskedByCustomer' added (optional); property 'experimentArmKey' added (optional); property 'experimentId' added (optional); property 'experimentWeight' added (optional); property 'followUpScheduleOverride' added (optional); property 'maxFollowUps' added (optional); property 'conversationAskedByCustomer' changed (annotations/descriptions) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `update_inbox_draft` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-51 | `0.1.1141` → `0.1.1184` | `write_with_claude` | description_changed | length 418 -&gt; 597 |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `confirm_harvest_job_companies` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `confirm_prospeo_company_accounts` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `customer_program` | description_changed | length 4817 -&gt; 4940 |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `customer_program` | input_schema_changed (schema_other) | property 'askIdentity' changed (annotations/descriptions) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `get_campaigns` | description_changed | length 101 -&gt; 207 |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `get_subskill_asset` | input_schema_changed (schema_widened) | property 'subskillName': enum values added |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `get_subskill_prompt` | input_schema_changed (schema_widened) | property 'subskillName': enum values added |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `lookup_sales_nav_filter` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `queue_campaign_cells` | input_schema_changed (schema_other) | property 'rowSelector' changed (annotations/descriptions) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `refill_v3_advance` | description_changed | length 2354 -&gt; 2467 |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `refill_v3_advance` | output_schema_changed |  |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `render_first_campaign_message` | description_changed | length 2882 -&gt; 3043 |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `render_first_campaign_message` | input_schema_changed (schema_other) | property 'alternative' added (optional); property 'answers' added (optional); property 'cardIds' added (optional); property 'email' added (optional); property 'event' added (optional); property 'firstName' added (optional); property 'linkedinProfileUrl' added (optional); property 'prospect' added (optional); property 'teammates' added (optional); property 'kind': enum values added; property 'comp… |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `search_harvest_jobs` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `search_prospeo_companies` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `search_sales_nav` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `search_signals` | input_schema_changed (schema_widened) | property 'workspaceId' added (optional) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `select_campaign_cells` | input_schema_changed (schema_other) | property 'rowSelector' changed (annotations/descriptions) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `start_campaign_message_preparation` | input_schema_changed (schema_other) | property 'rowSelector' changed (annotations/descriptions) |
| week 2026-52 | `0.1.1184` → `0.1.1203` | `upsert_battle_card` | input_schema_changed (schema_other) | property 'targetPersonas' added (optional); property 'initialDrafts': maxItems changed; property 'refreshDrafts': maxItems changed |


