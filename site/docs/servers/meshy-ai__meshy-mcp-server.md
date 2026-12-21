# `@meshy-ai/meshy-mcp-server`

| | |
|---|---|
| Latest observed version | `0.7.0` |
| Status | ok |
| Weekly downloads | 28789 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:1d009bb57e87e54d` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 4 |
| `releases_last_90d` | 15 |
| `median_days_between_releases` | 5.32 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (29)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `meshy_analyze_printability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `779ca2397b36` |
| `meshy_animate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8fcb079b5690` |
| `meshy_auto_split` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9719a23627e1` |
| `meshy_cancel_task` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `01f1a2844851` |
| `meshy_check_balance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `e2c5af91a665` |
| `meshy_convert` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `149fed5e8625` |
| `meshy_creative_lab` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c954b91bca02` |
| `meshy_download_model` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9cfb3383af2a` |
| `meshy_get_task_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a71d5d094896` |
| `meshy_image_to_3d` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `91ff14f53d23` |
| `meshy_image_to_image` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f7fa16575bd3` |
| `meshy_list_animations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `1c276742f78d` |
| `meshy_list_models` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `1fb5b9d74f68` |
| `meshy_list_tasks` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `5777f480ab9f` |
| `meshy_list_usage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `9782ee2594b2` |
| `meshy_multi_image_to_3d` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `f25bcba33586` |
| `meshy_process_multicolor` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `930963cb487a` |
| `meshy_relief` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `26360035f96e` |
| `meshy_remesh` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `f171c3cefa89` |
| `meshy_repair_printability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `7f753f5544af` |
| `meshy_resize` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `8e82034ef606` |
| `meshy_retexture` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `efa1b89a5f23` |
| `meshy_rig` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `86bf094726fc` |
| `meshy_send_to_slicer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bb41bc9e1728` |
| `meshy_text_to_3d` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1b061e8ec4dd` |
| `meshy_text_to_3d_refine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bb68835965d6` |
| `meshy_text_to_image` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f73467a71345` |
| `meshy_text_to_motion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8b766ea1968f` |
| `meshy_uv_unwrap` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `21c19f100af0` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `0.6.6` → `0.6.7` | `meshy_image_to_3d` | input_schema_changed (schema_other) | property 'model_type': enum values removed; property 'ai_model' changed (annotations/descriptions) |
| week 2026-45 | `0.6.6` → `0.6.7` | `meshy_text_to_3d` | input_schema_changed (schema_narrowed) | property 'model_type': enum values removed |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_creative_lab` | input_schema_changed (schema_other) | property 'build_options' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_image_to_3d` | description_changed | length 630 -&gt; 1451 |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_image_to_3d` | input_schema_changed (schema_other) | property 'texture_model' added (optional); property 'ai_model' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_image_to_image` | input_schema_changed (schema_other) | property 'aspect_ratio' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_multi_image_to_3d` | description_changed | length 531 -&gt; 1374 |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_multi_image_to_3d` | input_schema_changed (schema_other) | property 'texture_model' added (optional); property 'enable_pbr' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_retexture` | description_changed | length 447 -&gt; 884 |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_retexture` | input_schema_changed (schema_other) | property 'ai_model': enum values added; property 'enable_pbr' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_text_to_3d` | description_changed | length 843 -&gt; 1154 |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_text_to_3d` | input_schema_changed (schema_other) | property 'ai_model' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_text_to_3d_refine` | input_schema_changed (schema_other) | property 'texture_resolution' changed (annotations/descriptions) |
| week 2026-46 | `0.6.7` → `0.6.10` | `meshy_text_to_image` | input_schema_changed (schema_other) | property 'aspect_ratio' changed (annotations/descriptions) |
| week 2026-47 | `0.6.10` → `0.6.11` | `meshy_image_to_3d` | input_schema_changed (schema_other) | property 'texture_image_url' changed (annotations/descriptions) |
| week 2026-47 | `0.6.10` → `0.6.11` | `meshy_multi_image_to_3d` | input_schema_changed (schema_other) | property 'texture_image_url' changed (annotations/descriptions) |
| week 2026-47 | `0.6.10` → `0.6.11` | `meshy_text_to_3d_refine` | input_schema_changed (schema_other) | property 'texture_image_url' changed (annotations/descriptions) |


