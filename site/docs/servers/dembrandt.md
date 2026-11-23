# `dembrandt`

| | |
|---|---|
| Latest observed version | `0.41.0` |
| Status | ok |
| Weekly downloads | 28539 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.dembrandt/dembrandt |
| Surface hash | `sha256:0126aa8535480151` |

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
| `get_brand_identity` | — | yes | no | `36652cd35cbd` |
| `get_color_palette` | — | yes | no | `d9cd247a910c` |
| `get_component_styles` | — | yes | no | `fd363824a6af` |
| `get_design_tokens` | — | yes | no | `cc9f9d452b2c` |
| `get_findings` | — | no | no | `7168f7ff8368` |
| `get_job_status` | — | yes | no | `ecae47f06c8d` |
| `get_motion` | — | yes | no | `ffbb0128ff3a` |
| `get_spacing` | — | yes | no | `cb805f6eacb7` |
| `get_surfaces` | — | yes | no | `f8106e33332e` |
| `get_typography` | — | yes | no | `626fba58390f` |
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


