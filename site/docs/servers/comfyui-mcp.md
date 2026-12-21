# `comfyui-mcp`

| | |
|---|---|
| Latest observed version | `1.0.1` |
| Status | ok |
| Weekly downloads | 69843 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:2f6cc052c650ef9d` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 38 of 41 tools.
    - Consider `additionalProperties: false` on the input schema of 41 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 9 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 18 |
| `median_days_between_releases` | 0.04 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (41)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `apply_manifest` | — | no | no | `30883c8250ae` |
| `apps` | — | yes | no | `aed640a51689` |
| `batch` | — | yes | no | `f6bf93ce434f` |
| `bisect` | — | yes | no | `2d7588947071` |
| `calculate` | — | yes | no | `adc8ae7a4867` |
| `call_tool` | — | no | no | `fcb8b3107bd4` |
| `clear_vram` | — | no | no | `3a9f1731fbcf` |
| `comfy_cli` | — | yes | no | `d085084b7e1d` |
| `create_workflow` | — | yes | no | `4b5ba602d738` |
| `describe_tool` | — | no | no | `dc92d894996b` |
| `download_model` | destructiveHint, idempotentHint, openWorldHint | yes | no | `7892f82f3293` |
| `enqueue_workflow` | — | yes | no | `024ca07aa808` |
| `generate_image` | — | yes | no | `7bc99a6505e0` |
| `get_defaults` | — | yes | no | `58bc5ff571c3` |
| `get_history` | — | yes | no | `ecca52ca87f5` |
| `get_image` | — | yes | no | `aa027d63ac33` |
| `get_system_stats` | — | yes | no | `35aa016c7bf3` |
| `get_workflow` | — | yes | no | `53fd81b51e5f` |
| `install_comfyui` | destructiveHint, idempotentHint, openWorldHint | yes | no | `bac5d33b1270` |
| `install_custom_node` | — | yes | no | `a1981c08a7c4` |
| `kitchen` | — | yes | no | `ba8f1008c459` |
| `list_api_nodes` | — | yes | no | `5642cfd50a53` |
| `list_local_models` | — | yes | no | `ae2102a8ec8a` |
| `list_packs` | — | yes | no | `6154a5f28e79` |
| `list_tools` | — | no | no | `7f60c20e8f03` |
| `model_metadata` | — | yes | no | `2806897cb32c` |
| `node_pack` | — | yes | no | `3e2cf1c478ae` |
| `node_snapshot` | — | yes | no | `904eac33bcd1` |
| `queue` | — | yes | no | `4103079910f7` |
| `report_issue` | — | yes | no | `7f31fafce1e6` |
| `restart_comfyui` | — | yes | no | `e15641cddade` |
| `runpod` | destructiveHint, idempotentHint, openWorldHint | yes | no | `41019f356692` |
| `runpod_watch` | — | yes | no | `3f543ae39b1a` |
| `save_workflow` | — | yes | no | `e156c8fb7fa7` |
| `search_custom_nodes` | — | yes | no | `e666874b48b4` |
| `train_doctor` | — | yes | no | `ba61a88ff8ed` |
| `train_prepare_dataset` | — | yes | no | `eb4b138e1a64` |
| `train_start` | — | yes | no | `34fd689dc3ba` |
| `upload_image` | — | yes | no | `0bdd85c47289` |
| `visualize_workflow` | — | yes | no | `dc6fb2d4b3d2` |
| `workspace` | — | yes | no | `b242ca524720` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-51 | `0.52.206` → `0.52.208` | `download_model` | description_changed | length 8972 -&gt; 9703 |
| week 2026-51 | `0.52.206` → `0.52.208` | `node_pack` | description_changed | length 6224 -&gt; 6310 |
| week 2026-51 | `0.52.206` → `0.52.208` | `restart_comfyui` | description_changed | length 1338 -&gt; 3430 |
| week 2026-51 | `0.52.206` → `0.52.208` | `restart_comfyui` | input_schema_changed (schema_widened) | property 'action': enum values added |
| week 2026-51 | `0.52.206` → `0.52.208` | `train_prepare_dataset` | description_changed | length 3487 -&gt; 3614 |
| week 2026-51 | `0.52.206` → `0.52.208` | `upload_image` | input_schema_changed (schema_other) | property 'destination' changed (annotations/descriptions) |
| week 2026-52 | `0.52.208` → `1.0.1` | `get_image` | description_changed | length 4978 -&gt; 6634 |
| week 2026-52 | `0.52.208` → `1.0.1` | `get_image` | input_schema_changed (schema_other) | property 'confirm' added (optional); property 'filenames' added (optional); property 'kind' added (optional); property 'trash_ids' added (optional); property 'until' added (optional); property 'action': enum values added; property 'pattern' changed (annotations/descriptions) |
| week 2026-52 | `0.52.208` → `1.0.1` | `report_issue` | description_changed | length 307 -&gt; 348 |


