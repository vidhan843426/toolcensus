# `@letoribo/mcp-graphql-enhanced`

| | |
|---|---|
| Latest observed version | `5.4.4` |
| Status | ok |
| Weekly downloads | 59747 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:c638bff168a408e9` |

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
| `releases_last_90d` | 29 |
| `median_days_between_releases` | 1.17 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (2)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `introspect-schema` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `4134becbc0c6` |
| `query-graphql` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `030cdba1e743` |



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
| week 2026-52 | `5.2.1` → `5.4.4` | `introspect-schema` | description_changed | length 651 -&gt; 973 |
| week 2026-52 | `5.2.1` → `5.4.4` | `query-graphql` | description_changed | length 489 -&gt; 814 |
| week 2026-52 | `5.2.1` → `5.4.4` | `query-graphql` | input_schema_changed (schema_other) | property 'validateOnly' added (optional); property 'endpoint' changed (annotations/descriptions) |


