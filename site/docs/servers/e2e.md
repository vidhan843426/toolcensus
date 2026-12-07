# `e2e`

| | |
|---|---|
| Latest observed version | `0.26.1` |
| Status | ok |
| Weekly downloads | 1495513 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.e2e-inc/e2e |
| Surface hash | `sha256:f7ba0033198acea3` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 1 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 18 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 88 |
| `median_days_between_releases` | 1.0 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (4)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `call` | openWorldHint, readOnlyHint | yes | no | `c1925a7ad70a` |
| `close_session` | openWorldHint, readOnlyHint | no | yes | `0cb2bf751b99` |
| `open_session` | openWorldHint, readOnlyHint | no | yes | `a3a1455d77fa` |
| `tools` | openWorldHint, readOnlyHint | no | yes | `4bd32b4a429a` |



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
| week 2026-50 | `0.25.0` → `0.26.1` | `call` | description_changed | length 417 -&gt; 261 |
| week 2026-50 | `0.25.0` → `0.26.1` | `call` | input_schema_changed (schema_other) | property 'session' changed (annotations/descriptions) |
| week 2026-50 | `0.25.0` → `0.26.1` | `close_session` | description_changed | length 202 -&gt; 156 |
| week 2026-50 | `0.25.0` → `0.26.1` | `close_session` | input_schema_changed (schema_other) | property 'session' changed (annotations/descriptions) |
| week 2026-50 | `0.25.0` → `0.26.1` | `open_session` | description_changed | length 685 -&gt; 500 |
| week 2026-50 | `0.25.0` → `0.26.1` | `open_session` | input_schema_changed (schema_other) | property 'app' changed (annotations/descriptions) |
| week 2026-50 | `0.25.0` → `0.26.1` | `tools` | description_changed | length 557 -&gt; 142 |
| week 2026-50 | `0.25.0` → `0.26.1` | `tools` | input_schema_changed (schema_other) | property 'session' changed (annotations/descriptions) |


