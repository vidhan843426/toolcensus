# `@letoribo/mcp-graphql-enhanced`

| | |
|---|---|
| Latest observed version | `5.2.1` |
| Status | ok |
| Weekly downloads | 61600 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:ffed93769ea468fb` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 2 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 22 |
| `median_days_between_releases` | 1.27 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (2)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `introspect-schema` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3ce81bf1a5d6` |
| `query-graphql` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8fef03f99981` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `4.15.4` → `4.15.7` | `introspect-schema` | input_schema_changed (schema_other) | property 'typeDepth' changed (annotations/descriptions) |
| week 2026-49 | `4.18.0` → `5.0.2` | `introspect-schema` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-49 | `4.18.0` → `5.0.2` | `query-graphql` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-50 | `5.0.2` → `5.1.0` | `introspect-schema` | input_schema_changed (schema_narrowed) | property 'typeDepth': minimum added; property 'typeDepth': maximum added |
| week 2026-51 | `5.1.0` → `5.2.1` | `introspect-schema` | description_changed | length 492 -&gt; 651 |
| week 2026-51 | `5.1.0` → `5.2.1` | `introspect-schema` | input_schema_changed (schema_widened) | property 'filter' added (optional) |
| week 2026-51 | `5.1.0` → `5.2.1` | `introspect-schema` | annotations_changed |  |
| week 2026-51 | `5.1.0` → `5.2.1` | `query-graphql` | annotations_changed |  |


