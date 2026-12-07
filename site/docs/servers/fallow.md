# `fallow`

| | |
|---|---|
| Latest observed version | `3.54.0` |
| Status | ok |
| Weekly downloads | 3078330 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.fallow-rs/fallow |
| Surface hash | `sha256:4c411c177fcb648f` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 44 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 1 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 37 |
| `median_days_between_releases` | 0.46 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (45)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `analyze` | destructiveHint, openWorldHint, readOnlyHint | no | no | `fcd209d7ff7f` |
| `audit` | openWorldHint, readOnlyHint | no | no | `bc7914a8fdc9` |
| `check_architecture` | openWorldHint, readOnlyHint | no | no | `96b92f39700b` |
| `check_changed` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `62f923fb33b6` |
| `check_health` | destructiveHint, openWorldHint, readOnlyHint | no | no | `8d756f56caa1` |
| `check_runtime_coverage` | openWorldHint, readOnlyHint | yes | no | `f4cdd1a346c8` |
| `code_execute` | openWorldHint, readOnlyHint | yes | no | `3f0a7be71be3` |
| `decision_surface` | openWorldHint, readOnlyHint | no | no | `7c414694c0ea` |
| `fallow_explain` | openWorldHint, readOnlyHint | yes | no | `1751e13cd2dc` |
| `feature_flags` | openWorldHint, readOnlyHint | no | no | `c9a0ae83f518` |
| `find_dupes` | destructiveHint, openWorldHint, readOnlyHint | no | no | `85f96288c116` |
| `find_similar_code` | openWorldHint, readOnlyHint | no | no | `d12d8b9317b9` |
| `fix_apply` | destructiveHint, readOnlyHint | no | no | `afb66c7fd6ea` |
| `fix_preview` | openWorldHint, readOnlyHint | no | no | `6df75b932aca` |
| `get_blast_radius` | openWorldHint, readOnlyHint | yes | no | `d514b4a4a706` |
| `get_cleanup_candidates` | openWorldHint, readOnlyHint | yes | no | `29779355233b` |
| `get_cloud_deployment_changes` | openWorldHint, readOnlyHint | yes | no | `36bb766bfd93` |
| `get_cloud_review_packet` | openWorldHint, readOnlyHint | yes | no | `b624ec87b488` |
| `get_cloud_runtime_context` | openWorldHint, readOnlyHint | yes | no | `8b0aa66e4c69` |
| `get_hot_paths` | openWorldHint, readOnlyHint | yes | no | `12dcb05c4d06` |
| `get_importance` | openWorldHint, readOnlyHint | yes | no | `dd7a0c3a34c9` |
| `get_token_blast_radius` | idempotentHint, openWorldHint, readOnlyHint | no | no | `bc129502956d` |
| `guard` | openWorldHint, readOnlyHint | yes | no | `9776777e3ceb` |
| `impact` | idempotentHint, openWorldHint, readOnlyHint | no | no | `d632d8250d6b` |
| `impact_all` | idempotentHint, openWorldHint, readOnlyHint | no | no | `5466fcd2ae46` |
| `impact_closure` | openWorldHint, readOnlyHint | yes | no | `4616ba9a6c63` |
| `inspect_similar_code` | openWorldHint, readOnlyHint | yes | no | `662e060dd04e` |
| `inspect_target` | openWorldHint, readOnlyHint | yes | no | `c08f3106e079` |
| `list_boundaries` | openWorldHint, readOnlyHint | no | no | `d7b860457fe1` |
| `list_suppressions` | openWorldHint, readOnlyHint | no | no | `c2395a4de89a` |
| `mutation_inspect` | openWorldHint, readOnlyHint | yes | no | `44da87be5b33` |
| `mutation_plan` | openWorldHint, readOnlyHint | no | no | `b6666894e128` |
| `mutation_tasks` | openWorldHint, readOnlyHint | no | no | `13461f8a31f8` |
| `project_info` | openWorldHint, readOnlyHint | no | no | `ec3c5a60030f` |
| `recommend` | openWorldHint, readOnlyHint | no | no | `f19ca40d578a` |
| `security_candidates` | openWorldHint, readOnlyHint | no | no | `d3c98e23a9b4` |
| `submit_feedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d7aee20a6f45` |
| `symbol_impact` | openWorldHint, readOnlyHint | yes | yes | `e25522680b49` |
| `trace_clone` | openWorldHint, readOnlyHint | no | no | `f21cc06f127c` |
| `trace_dependency` | openWorldHint, readOnlyHint | yes | no | `b0ec8660f6af` |
| `trace_error` | openWorldHint, readOnlyHint | yes | no | `0242ccee60b3` |
| `trace_export` | openWorldHint, readOnlyHint | yes | no | `090fc0eeea1f` |
| `trace_file` | openWorldHint, readOnlyHint | yes | no | `e058a2ba3f98` |
| `trace_import_path` | openWorldHint, readOnlyHint | yes | no | `a7e70a81b477` |
| `trace_symbol` | openWorldHint, readOnlyHint | yes | no | `6e63d107fd6b` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `3.43.1` → `3.47.0` | `analyze` | description_changed | length 2141 -&gt; 2077 |
| week 2026-48 | `3.43.1` → `3.47.0` | `check_health` | input_schema_changed (schema_other) | property 'save_snapshot' changed (annotations/descriptions) |
| week 2026-48 | `3.43.1` → `3.47.0` | `decision_surface` | description_changed | length 1810 -&gt; 1802 |
| week 2026-48 | `3.43.1` → `3.47.0` | `inspect_target` | input_schema_changed (schema_other) | property 'cloud' changed (annotations/descriptions) |
| week 2026-48 | `3.43.1` → `3.47.0` | `recommend` | description_changed | length 1300 -&gt; 1292 |
| week 2026-49 | `3.47.0` → `3.51.0` | `submit_feedback` | tool_added |  |
| week 2026-49 | `3.47.0` → `3.51.0` | `analyze` | description_changed | length 2077 -&gt; 2098 |
| week 2026-49 | `3.47.0` → `3.51.0` | `audit` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `check_architecture` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `check_changed` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `check_health` | input_schema_changed (schema_other) | property 'shallow_directories' added (optional); property 'top' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `check_runtime_coverage` | input_schema_changed (schema_other) | property 'top' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `code_execute` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `find_dupes` | input_schema_changed (schema_other) | property 'threshold' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `fix_apply` | description_changed | length 4172 -&gt; 4028 |
| week 2026-49 | `3.47.0` → `3.51.0` | `fix_preview` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `get_blast_radius` | description_changed | length 831 -&gt; 895 |
| week 2026-49 | `3.47.0` → `3.51.0` | `get_blast_radius` | input_schema_changed (schema_other) | property 'top' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `get_cleanup_candidates` | input_schema_changed (schema_other) | property 'top' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `get_hot_paths` | input_schema_changed (schema_other) | property 'top' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `get_importance` | input_schema_changed (schema_other) | property 'top' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `get_token_blast_radius` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `impact_all` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `project_info` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `security_candidates` | other_changed | title or other top-level field changed |
| week 2026-49 | `3.47.0` → `3.51.0` | `trace_clone` | input_schema_changed (schema_other) | property 'threshold' changed (annotations/descriptions) |
| week 2026-49 | `3.47.0` → `3.51.0` | `trace_file` | other_changed | title or other top-level field changed |
| week 2026-50 | `3.51.0` → `3.54.0` | `analyze` | input_schema_changed (schema_widened) | property 'no_baseline' added (optional) |
| week 2026-50 | `3.51.0` → `3.54.0` | `audit` | input_schema_changed (schema_widened) | property 'fail_on_warnings' added (optional); property 'no_baseline' added (optional) |
| week 2026-50 | `3.51.0` → `3.54.0` | `check_architecture` | input_schema_changed (schema_widened) | property 'no_baseline' added (optional) |
| week 2026-50 | `3.51.0` → `3.54.0` | `check_changed` | input_schema_changed (schema_widened) | property 'no_baseline' added (optional) |
| week 2026-50 | `3.51.0` → `3.54.0` | `check_health` | input_schema_changed (schema_widened) | property 'no_baseline' added (optional) |
| week 2026-50 | `3.51.0` → `3.54.0` | `find_dupes` | input_schema_changed (schema_widened) | property 'no_baseline' added (optional) |


