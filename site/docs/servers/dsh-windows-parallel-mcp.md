# `dsh-windows-parallel-mcp`

| | |
|---|---|
| Latest observed version | `0.33.0` |
| Status | ok |
| Weekly downloads | 174673 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:653a32f19274547a` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 1 of 1 tools.
    - Consider `additionalProperties: false` on the input schema of 1 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 0 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 118 |
| `median_days_between_releases` | 0.01 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (1)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `wpm` | — | yes | no | `9b43c1473955` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-50 | `0.17.0` → `0.24.1` | `wpm` | input_schema_changed (schema_other) | schema changed |
| week 2026-51 | `0.24.1` → `0.33.0` | `wpm` | description_changed | length 9655 -&gt; 16222 |
| week 2026-51 | `0.24.1` → `0.33.0` | `wpm` | input_schema_changed (schema_widened) | property 'action': enum values added |


