# `e2e`

| | |
|---|---|
| Latest observed version | `0.25.0` |
| Status | ok |
| Weekly downloads | 1371900 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.e2e-inc/e2e |
| Surface hash | `sha256:c7c015e5483f288d` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 1 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 16 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 82 |
| `median_days_between_releases` | 1.0 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (4)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `call` | openWorldHint, readOnlyHint | yes | no | `92b291f45a19` |
| `close_session` | openWorldHint, readOnlyHint | no | yes | `3f4bc1be1ea3` |
| `open_session` | openWorldHint, readOnlyHint | no | yes | `d94307b3531c` |
| `tools` | openWorldHint, readOnlyHint | no | yes | `bdfa1ffb88d6` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `0.23.1` → `0.24.0` | `run_tests` | tool_removed |  |
| week 2026-49 | `0.24.0` → `0.25.0` | `call` | description_changed | length 342 -&gt; 417 |
| week 2026-49 | `0.24.0` → `0.25.0` | `call` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-49 | `0.24.0` → `0.25.0` | `close_session` | description_changed | length 138 -&gt; 202 |
| week 2026-49 | `0.24.0` → `0.25.0` | `open_session` | description_changed | length 795 -&gt; 685 |
| week 2026-49 | `0.24.0` → `0.25.0` | `open_session` | input_schema_changed (schema_widened) | property 'attach' added (optional); property 'path' added (optional) |
| week 2026-49 | `0.24.0` → `0.25.0` | `tools` | description_changed | length 545 -&gt; 557 |


