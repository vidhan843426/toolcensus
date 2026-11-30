# `dembrandt`

| | |
|---|---|
| Latest observed version | `0.43.0` |
| Status | ok |
| Weekly downloads | 29159 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.dembrandt/dembrandt |
| Surface hash | `sha256:f8e5ade4349199cc` |

!!! tip "Improvement hints"
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 21 of 21 tools.
    - Consider `additionalProperties: false` on the input schema of 20 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 6 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 22 |
| `median_days_between_releases` | 1.66 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (21)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `cancel_job` | — | yes | no | `90682b576bbc` |
| `check_contrast` | — | yes | no | `f6cb788e04b9` |
| `check_robots` | — | yes | no | `0a47e567b414` |
| `compute_drift` | — | no | no | `bd9acbbd1044` |
| `export_dtcg` | — | no | no | `176d8f6c4739` |
| `export_shadcn` | — | no | no | `710064a8958f` |
| `export_tailwind` | — | no | no | `8d3e6fe706a8` |
| `generate_design_md` | — | no | no | `a187f49ab10d` |
| `get_brand_identity` | — | yes | no | `6b8c5b20dc44` |
| `get_color_palette` | — | yes | no | `61716c057ee4` |
| `get_component_styles` | — | yes | no | `f125876b64ac` |
| `get_design_tokens` | — | yes | no | `ee954120618a` |
| `get_findings` | — | no | no | `7168f7ff8368` |
| `get_job_status` | — | yes | no | `ecae47f06c8d` |
| `get_motion` | — | yes | no | `7a9a5650ee45` |
| `get_spacing` | — | yes | no | `b33c1a33c073` |
| `get_surfaces` | — | yes | no | `914649859afa` |
| `get_typography` | — | yes | no | `6c6dd026cad3` |
| `list_jobs` | — | no | no | `ebae7c062a7b` |
| `render_report` | — | no | no | `b5eedbdb2e38` |
| `validate_dtcg` | — | yes | no | `dd4b55b4fba6` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `0.39.2` → `0.41.0` | `get_brand_identity` | description_changed | length 667 -&gt; 670 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_color_palette` | description_changed | length 723 -&gt; 726 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_component_styles` | description_changed | length 652 -&gt; 655 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_design_tokens` | description_changed | length 925 -&gt; 928 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_job_status` | description_changed | length 202 -&gt; 389 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_job_status` | input_schema_changed (schema_widened) | property 'include_result' added (optional); property 'wait_seconds' added (optional) |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_motion` | description_changed | length 544 -&gt; 547 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_spacing` | description_changed | length 490 -&gt; 493 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_surfaces` | description_changed | length 550 -&gt; 553 |
| week 2026-48 | `0.39.2` → `0.41.0` | `get_typography` | description_changed | length 762 -&gt; 765 |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_brand_identity` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_color_palette` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_component_styles` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_design_tokens` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_motion` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_spacing` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_surfaces` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |
| week 2026-49 | `0.41.0` → `0.43.0` | `get_typography` | input_schema_changed (schema_other) | property 'basicAuth' changed (annotations/descriptions) |


