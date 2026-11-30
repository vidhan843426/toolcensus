# `@tinycloud/mcp`

| | |
|---|---|
| Latest observed version | `0.11.0` |
| Status | ok |
| Weekly downloads | 16506 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:ca3b86592a1bad62` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 7 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 274 |
| `median_days_between_releases` | 0.07 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (21)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `tinycloud_account_applications_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `5b10c72f95ed` |
| `tinycloud_account_spaces_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `ab91c6c5ad96` |
| `tinycloud_auth_capabilities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `3ebf7b47bbde` |
| `tinycloud_auth_import` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6285a0d5980d` |
| `tinycloud_auth_read_scope` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a1d789688a67` |
| `tinycloud_auth_request` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3e7db594d31f` |
| `tinycloud_auth_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `37c33ca12500` |
| `tinycloud_knowledge_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `0b0d157a1247` |
| `tinycloud_knowledge_read` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ad7233ec0613` |
| `tinycloud_kv_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aa8278ceb67c` |
| `tinycloud_kv_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `58cda34a7a28` |
| `tinycloud_kv_head` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `51b9bca41f9b` |
| `tinycloud_kv_list` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c8a707c8dcf5` |
| `tinycloud_kv_put` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ebe675d77bf9` |
| `tinycloud_read` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `afb718ad9378` |
| `tinycloud_secrets_get` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `95a358cd17bd` |
| `tinycloud_secrets_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8c2a4936638b` |
| `tinycloud_sql_execute` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d3b083f1fa0f` |
| `tinycloud_sql_query` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8ac36bce503f` |
| `tinycloud_sql_schema_inspect` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `13eb8628438a` |
| `tinycloud_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `a75dc63da48c` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_account_applications_list` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_account_spaces_list` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_auth_capabilities` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_auth_import` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_auth_read_scope` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_auth_request` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_auth_status` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_knowledge_list` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_knowledge_read` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_delete` | description_changed | length 149 -&gt; 153 |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_delete` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_get` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_head` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_list` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_put` | description_changed | length 149 -&gt; 153 |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_kv_put` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_read` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_secrets_get` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_secrets_status` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_sql_execute` | description_changed | length 283 -&gt; 396 |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_sql_execute` | input_schema_changed (schema_other) | property 'acknowledgeDatabaseWideAuthority' changed (annotations/descriptions) |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_sql_execute` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_sql_query` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_sql_schema_inspect` | output_schema_changed |  |
| week 2026-48 | `0.9.1` → `0.11.0` | `tinycloud_status` | output_schema_changed |  |


