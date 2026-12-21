# `@modelcontextprotocol/server-memory`

| | |
|---|---|
| Latest observed version | `2.2.4` |
| Status | ok |
| Weekly downloads | 226923 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:756ccbd68b61a5a6` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 9 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 3 |
| `maintainer_count` | 6 |
| `releases_last_90d` | 9 |
| `median_days_between_releases` | 8.6 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (9)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `add_observations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4d75680ae765` |
| `create_entities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `60bce5ffea18` |
| `create_relations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `99dd1feb7fed` |
| `delete_entities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e43bb6d53a07` |
| `delete_observations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e3a38069a901` |
| `delete_relations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `cb091cb036ae` |
| `open_nodes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d7cb69f81228` |
| `read_graph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `89ac34d012f7` |
| `search_nodes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `edac315bc1ec` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-46 | `2.0.1` → `2.1.0` | `add_observations` | annotations_changed |  |
| week 2026-46 | `2.0.1` → `2.1.0` | `create_entities` | annotations_changed |  |
| week 2026-46 | `2.0.1` → `2.1.0` | `create_relations` | annotations_changed |  |
| week 2026-46 | `2.0.1` → `2.1.0` | `open_nodes` | description_changed | length 57 -&gt; 373 |
| week 2026-46 | `2.0.1` → `2.1.0` | `open_nodes` | input_schema_changed (schema_widened) | property 'observationLimit' added (optional) |
| week 2026-46 | `2.0.1` → `2.1.0` | `open_nodes` | output_schema_changed |  |
| week 2026-46 | `2.0.1` → `2.1.0` | `read_graph` | description_changed | length 31 -&gt; 266 |
| week 2026-46 | `2.0.1` → `2.1.0` | `read_graph` | input_schema_changed (schema_widened) | property 'entityTypes' added (optional); property 'observationLimit' added (optional) |
| week 2026-46 | `2.0.1` → `2.1.0` | `read_graph` | output_schema_changed |  |
| week 2026-46 | `2.0.1` → `2.1.0` | `search_nodes` | description_changed | length 56 -&gt; 389 |
| week 2026-46 | `2.0.1` → `2.1.0` | `search_nodes` | input_schema_changed (schema_widened) | property 'limit' added (optional); property 'observationLimit' added (optional) |
| week 2026-46 | `2.0.1` → `2.1.0` | `search_nodes` | output_schema_changed |  |
| week 2026-47 | `2.1.0` → `2.1.1` | `add_observations` | input_schema_changed (schema_other) | property 'observations' changed (annotations/descriptions) |
| week 2026-47 | `2.1.0` → `2.1.1` | `create_entities` | input_schema_changed (schema_other) | property 'entities' changed (annotations/descriptions) |
| week 2026-47 | `2.1.0` → `2.1.1` | `create_relations` | input_schema_changed (schema_other) | property 'relations' changed (annotations/descriptions) |
| week 2026-47 | `2.1.0` → `2.1.1` | `delete_entities` | description_changed | length 80 -&gt; 328 |
| week 2026-47 | `2.1.0` → `2.1.1` | `delete_observations` | input_schema_changed (schema_other) | property 'deletions' changed (annotations/descriptions) |
| week 2026-47 | `2.1.0` → `2.1.1` | `delete_relations` | description_changed | length 50 -&gt; 378 |
| week 2026-50 | `2.2.2` → `2.2.3` | `create_relations` | description_changed | length 106 -&gt; 259 |
| week 2026-50 | `2.2.2` → `2.2.3` | `create_relations` | output_schema_changed |  |
| week 2026-52 | `2.2.3` → `2.2.4` | `add_observations` | description_changed | length 64 -&gt; 216 |
| week 2026-52 | `2.2.3` → `2.2.4` | `read_graph` | description_changed | length 266 -&gt; 370 |


