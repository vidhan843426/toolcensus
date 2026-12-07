# `next-devtools-mcp`

| | |
|---|---|
| Latest observed version | `0.4.2` |
| Status | ok |
| Weekly downloads | 244644 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:4055d1187fa29028` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 4 of 4 tools.
    - Consider `additionalProperties: false` on the input schema of 4 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 2 |
| `median_days_between_releases` | 0.7 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (4)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `browser_eval` | — | no | no | `1f3ad79f5bf6` |
| `nextjs_call` | — | yes | no | `7b4f97710001` |
| `nextjs_docs` | — | no | no | `5a6ece21df57` |
| `nextjs_index` | — | no | no | `ae2ab942e7d7` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-49 | `0.4.0` → `0.4.2` | `browser_eval` | input_schema_changed (schema_other) | property 'task' changed (annotations/descriptions) |
| week 2026-49 | `0.4.0` → `0.4.2` | `nextjs_call` | input_schema_changed (schema_other) | property 'port': type widened; property 'port' now required; property 'toolName' now required; property 'args': type changed |
| week 2026-49 | `0.4.0` → `0.4.2` | `nextjs_docs` | description_changed | length 609 -&gt; 686 |
| week 2026-49 | `0.4.0` → `0.4.2` | `nextjs_docs` | input_schema_changed (schema_other) | property 'project_path' changed (annotations/descriptions) |
| week 2026-49 | `0.4.0` → `0.4.2` | `nextjs_index` | input_schema_changed (schema_widened) | property 'port': type widened |


