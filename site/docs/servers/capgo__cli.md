# `@capgo/cli`

| | |
|---|---|
| Latest observed version | `8.129.2` |
| Status | ok |
| Weekly downloads | 100667 |
| Protocol version | 2025-11-25 |
| Registry entry | app.capgo/cli |
| Surface hash | `sha256:a5ae1ef15cb9febb` |

!!! tip "Improvement hints"
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 47 of 59 tools.
    - Consider `additionalProperties: false` on the input schema of 59 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 19 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 143 |
| `median_days_between_releases` | 0.2 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (59)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `cancel_capgo_build` | — | yes | no | `9eb8b0040a1c` |
| `capgo_add_app` | — | yes | no | `22ddd47413f3` |
| `capgo_add_channel` | — | yes | no | `ccfba99e49a0` |
| `capgo_add_organization` | — | yes | no | `3ec57d1e5cb6` |
| `capgo_build_logs` | — | yes | no | `a1380acfdd9d` |
| `capgo_build_wait` | — | yes | no | `0807daf7c710` |
| `capgo_builder_credentials_manage` | — | yes | no | `d5266c686ba4` |
| `capgo_builder_onboarding_explain` | — | no | no | `69ce4964a04e` |
| `capgo_builder_onboarding_next_step` | — | no | no | `eb909fa718cc` |
| `capgo_check_compatibility` | — | yes | no | `3338f409594e` |
| `capgo_cleanup_bundles` | — | yes | no | `59880a6771ec` |
| `capgo_delete_app` | — | yes | no | `facb86650747` |
| `capgo_delete_bundle` | — | yes | no | `a58aff5f3f74` |
| `capgo_delete_channel` | — | yes | no | `375b48c116de` |
| `capgo_delete_organization` | destructiveHint | yes | no | `ae9186a18825` |
| `capgo_doctor` | — | no | no | `3dfc106af516` |
| `capgo_generate_encryption_keys` | — | no | no | `f6451dbf30f8` |
| `capgo_get_account` | readOnlyHint | no | no | `60c50707b9ee` |
| `capgo_get_account_id` | — | no | no | `95a214a4c274` |
| `capgo_get_build_logs` | — | yes | no | `d3e291e56467` |
| `capgo_get_build_status` | — | yes | no | `1b5b7a1a3b3c` |
| `capgo_get_current_bundle` | — | yes | no | `71568c611b26` |
| `capgo_get_simulator` | — | yes | no | `0354251e0f44` |
| `capgo_get_skill` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `490e859ed70e` |
| `capgo_get_stats` | — | yes | no | `a77a77a17232` |
| `capgo_invite_organization_member` | openWorldHint | yes | no | `d6546105d834` |
| `capgo_list_apps` | — | no | no | `4b86149a6206` |
| `capgo_list_bundles` | — | yes | no | `a407e2bbd5ac` |
| `capgo_list_channels` | — | yes | no | `b27ddedadcce` |
| `capgo_list_organization_members` | readOnlyHint | yes | no | `5b8e02f1b03b` |
| `capgo_list_organizations` | — | no | no | `bc35201399ba` |
| `capgo_list_skills` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `830545a421cc` |
| `capgo_live_update_onboarding_explain` | — | no | no | `8a45e07a7ad3` |
| `capgo_live_update_onboarding_next_step` | — | no | no | `7c8dd6c6b70d` |
| `capgo_login` | — | yes | no | `40de430e33dc` |
| `capgo_logout` | — | no | no | `cea8791abf93` |
| `capgo_migrate_appflow` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `00864afe288d` |
| `capgo_observe` | — | yes | no | `9dc6e543f9ea` |
| `capgo_probe` | — | yes | no | `960213d5fa49` |
| `capgo_promote_channel` | — | yes | no | `fbdee6cd293a` |
| `capgo_remove_organization_member` | destructiveHint | yes | no | `77ed1276fae7` |
| `capgo_request_build` | — | yes | no | `593c54a24b22` |
| `capgo_search_docs` | openWorldHint, readOnlyHint | yes | no | `5a0d19d8053d` |
| `capgo_set_project_dir` | — | yes | no | `0e5edbff5f28` |
| `capgo_simulator_command` | — | yes | no | `9745e2773da5` |
| `capgo_star_all_repositories` | — | no | no | `eadb4dfce3f2` |
| `capgo_star_repository` | — | no | no | `798e090865b9` |
| `capgo_start_simulator` | — | yes | no | `12ecec6f29f8` |
| `capgo_stop_simulator` | — | yes | no | `a78dd4ea499b` |
| `capgo_update_account` | destructiveHint | no | no | `e7d4f137a6dd` |
| `capgo_update_app` | — | yes | no | `bece57e6faa2` |
| `capgo_update_channel` | — | yes | no | `0a143dddcf0c` |
| `capgo_update_organization` | destructiveHint | yes | no | `8a0d1ce2c057` |
| `capgo_update_organization_member_role` | destructiveHint | yes | no | `4f2241a56e27` |
| `capgo_upload_bundle` | — | yes | no | `8061b0b0c597` |
| `capgo_whoami` | — | no | no | `fafcbc099602` |
| `start_capgo_build` | — | yes | no | `3d55cfd141e6` |
| `start_capgo_builder_onboarding` | — | no | no | `6407b74a6ea4` |
| `start_capgo_live_update_onboarding` | — | no | no | `a77e40667470` |



## Change history

No tool-definition changes observed.
