# `@statelyai/mcp`

| | |
|---|---|
| Latest observed version | `0.34.2` |
| Status | ok |
| Weekly downloads | 30118 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:c2efb7f17830b802` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider adding a `repository` field pointing at the public source repository.
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 20 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 41 |
| `median_days_between_releases` | 1.45 |
| `repo_linked` | False |
| `registry_listed` | False |



## Tools (22)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `apply_machine_patches` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `87a2334b21b6` |
| `check_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `fb02dadc7c9e` |
| `convert_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `83f9ecf1d693` |
| `diff_machines` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f548adc76080` |
| `export_machine_image` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `87ce1b72b048` |
| `extract_machines_from_code` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `83f4db543ac5` |
| `generate_graph_paths` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `adad30e58555` |
| `get_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6905b7a9903a` |
| `get_stately_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d1cd7a4dbaf8` |
| `get_stately_project` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a8a79ca33bf3` |
| `list_machines` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `1b4d76f1ebde` |
| `list_stately_project_machines` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6d955bf57086` |
| `list_stately_projects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `770ef148015b` |
| `read_visualization_workspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `63c6e3bb7da2` |
| `report_visualization_rendered` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `dce0ca763b82` |
| `review_machine_implementation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d8ed020f356b` |
| `simulate_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `84d029eb61b9` |
| `update_visualization_workspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `9f0ce75eb047` |
| `validate_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `cba512a4440c` |
| `visualize_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `7d14ca945a59` |
| `visualize_machines` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fedc9ffc2321` |
| `visualize_stately_machine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c26541a1600b` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `0.21.0` → `0.23.0` | `read_visualization_workspace` | tool_added |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `update_visualization_workspace` | tool_added |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `visualize_machines` | tool_added |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `analyze_stately_test_report` | tool_removed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `coverage_report` | tool_removed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `generate_test_paths` | tool_removed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `get_stately_testing_guidance` | tool_removed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `verify` | tool_removed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `get_stately_machine` | output_schema_changed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `get_stately_project` | output_schema_changed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `list_stately_project_machines` | output_schema_changed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `list_stately_projects` | output_schema_changed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `visualize_machine` | input_schema_changed (schema_widened) | property 'focus' added (optional); property 'machineId' added (optional); property 'name' added (optional); property 'workspaceId' added (optional) |
| week 2026-45 | `0.21.0` → `0.23.0` | `visualize_machine` | output_schema_changed |  |
| week 2026-45 | `0.21.0` → `0.23.0` | `visualize_stately_machine` | output_schema_changed |  |
| week 2026-46 | `0.23.0` → `0.26.1` | `apply_machine_patches` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `convert_machine` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `diff_machines` | input_schema_changed (schema_other) | property 'base' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `generate_graph_paths` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `read_visualization_workspace` | other_changed | title or other top-level field changed |
| week 2026-46 | `0.23.0` → `0.26.1` | `review_machine_implementation` | input_schema_changed (schema_other) | property 'base' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `simulate_machine` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `validate_machine` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `visualize_machine` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `visualize_machines` | input_schema_changed (schema_other) | property 'models' changed (annotations/descriptions) |
| week 2026-46 | `0.23.0` → `0.26.1` | `visualize_stately_machine` | other_changed | title or other top-level field changed |
| week 2026-47 | `0.26.1` → `0.28.1` | `check_machine` | tool_added |  |
| week 2026-47 | `0.26.1` → `0.28.1` | `export_machine_image` | tool_added |  |
| week 2026-47 | `0.26.1` → `0.28.1` | `get_stately_project` | output_schema_changed |  |
| week 2026-47 | `0.26.1` → `0.28.1` | `list_stately_projects` | output_schema_changed |  |
| week 2026-47 | `0.26.1` → `0.28.1` | `read_visualization_workspace` | other_changed | title or other top-level field changed |
| week 2026-47 | `0.26.1` → `0.28.1` | `visualize_machine` | output_schema_changed |  |
| week 2026-47 | `0.26.1` → `0.28.1` | `visualize_machines` | other_changed | title or other top-level field changed |
| week 2026-47 | `0.26.1` → `0.28.1` | `visualize_stately_machine` | output_schema_changed |  |
| week 2026-48 | `0.28.1` → `0.31.0` | `apply_machine_patches` | input_schema_changed (schema_other) | property 'to': enum values added; property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `convert_machine` | description_changed | length 130 -&gt; 194 |
| week 2026-48 | `0.28.1` → `0.31.0` | `convert_machine` | input_schema_changed (schema_other) | property 'to': enum values added; property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `diff_machines` | input_schema_changed (schema_other) | property 'base' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `export_machine_image` | description_changed | length 173 -&gt; 186 |
| week 2026-48 | `0.28.1` → `0.31.0` | `export_machine_image` | input_schema_changed (schema_other) | property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `generate_graph_paths` | input_schema_changed (schema_other) | property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `get_stately_machine` | output_schema_changed |  |
| week 2026-48 | `0.28.1` → `0.31.0` | `read_visualization_workspace` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.28.1` → `0.31.0` | `review_machine_implementation` | input_schema_changed (schema_other) | property 'base' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `simulate_machine` | input_schema_changed (schema_other) | property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `validate_machine` | input_schema_changed (schema_other) | property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `visualize_machine` | description_changed | length 364 -&gt; 475 |
| week 2026-48 | `0.28.1` → `0.31.0` | `visualize_machine` | input_schema_changed (schema_other) | property 'autoColor' added (optional); property 'format' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `visualize_machines` | input_schema_changed (schema_other) | property 'autoColor' added (optional); property 'models' changed (annotations/descriptions) |
| week 2026-48 | `0.28.1` → `0.31.0` | `visualize_stately_machine` | other_changed | title or other top-level field changed |
| week 2026-49 | `0.31.0` → `0.34.2` | `check_machine` | description_changed | length 563 -&gt; 649 |
| week 2026-49 | `0.31.0` → `0.34.2` | `check_machine` | input_schema_changed (schema_other) | property 'rules' no longer required; property 'rules' changed (annotations/descriptions) |
| week 2026-49 | `0.31.0` → `0.34.2` | `export_machine_image` | input_schema_changed (schema_widened) | property 'autoColor' added (optional) |
| week 2026-49 | `0.31.0` → `0.34.2` | `read_visualization_workspace` | description_changed | length 140 -&gt; 145 |
| week 2026-49 | `0.31.0` → `0.34.2` | `read_visualization_workspace` | input_schema_changed (schema_widened) | property 'offset' added (optional) |
| week 2026-49 | `0.31.0` → `0.34.2` | `read_visualization_workspace` | annotations_changed |  |
| week 2026-49 | `0.31.0` → `0.34.2` | `update_visualization_workspace` | annotations_changed |  |
| week 2026-49 | `0.31.0` → `0.34.2` | `visualize_machine` | description_changed | length 475 -&gt; 575 |
| week 2026-49 | `0.31.0` → `0.34.2` | `visualize_machine` | input_schema_changed (schema_other) | property 'presentation' added (optional); property 'autoColor' changed (annotations/descriptions) |
| week 2026-49 | `0.31.0` → `0.34.2` | `visualize_machine` | output_schema_changed |  |
| week 2026-49 | `0.31.0` → `0.34.2` | `visualize_machines` | input_schema_changed (schema_other) | property 'autoColor' changed (annotations/descriptions) |
| week 2026-49 | `0.31.0` → `0.34.2` | `visualize_machines` | annotations_changed |  |
| week 2026-49 | `0.31.0` → `0.34.2` | `visualize_stately_machine` | output_schema_changed |  |


