# `kordoc`

| | |
|---|---|
| Latest observed version | `4.25.54` |
| Status | ok |
| Weekly downloads | 128988 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.chrisryugj/kordoc |
| Surface hash | `sha256:cb7bdc4562f4cb20` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 23 of 23 tools.
    - Consider `additionalProperties: false` on the input schema of 23 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 6 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 236 |
| `median_days_between_releases` | 0.22 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (23)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `add_memo` | — | yes | no | `09ccffb1411f` |
| `agency_pack_info` | — | yes | no | `9ba790116f55` |
| `build_agency_pack` | — | yes | no | `9267f64f5fcf` |
| `compare_documents` | — | yes | no | `ecc7a56f5b3c` |
| `convert_to_hwpx` | — | yes | no | `f94f48ea313f` |
| `crop_regions` | — | yes | no | `2cac515f87f9` |
| `detect_format` | — | yes | no | `a8140236d5f9` |
| `extract_profile` | — | yes | no | `b5a8a4f9bfbe` |
| `extract_tables` | — | yes | no | `fd1e8551b417` |
| `fill_form` | — | no | no | `a395e9c60318` |
| `generate_document` | — | yes | no | `bc5dba47655a` |
| `lint_document` | — | no | no | `6da7d10df0a1` |
| `parse_chunks` | — | yes | no | `a868c7b00772` |
| `parse_document` | — | yes | no | `7e612c7adb93` |
| `parse_form` | — | yes | no | `70c8b5e46ec8` |
| `parse_metadata` | — | yes | no | `53baa333e95b` |
| `parse_pages` | — | yes | no | `d118c1741afc` |
| `parse_table` | — | yes | no | `71db4d02e532` |
| `patch_document` | — | yes | no | `62b435731090` |
| `place_seal` | — | yes | no | `e5c3b2684e84` |
| `redact_document` | — | yes | no | `a7140d739a49` |
| `render_document` | — | yes | no | `dd59fdee55a1` |
| `writing_guide` | — | no | no | `2db4f8b38de0` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-46 | `4.24.38` → `4.24.57` | `convert_to_hwpx` | description_changed | length 270 -&gt; 267 |
| week 2026-46 | `4.24.38` → `4.24.57` | `parse_document` | input_schema_changed (schema_widened) | property 'ocr_rec': enum values added |
| week 2026-47 | `4.24.57` → `4.24.81` | `generate_document` | input_schema_changed (schema_other) | property 'column_gap_mm' added (optional); property 'column_line' added (optional); property 'output_path' changed (annotations/descriptions) |
| week 2026-47 | `4.24.57` → `4.24.81` | `parse_document` | description_changed | length 243 -&gt; 270 |
| week 2026-47 | `4.24.57` → `4.24.81` | `parse_document` | input_schema_changed (schema_other) | property 'file_path' changed (annotations/descriptions) |
| week 2026-48 | `4.24.81` → `4.25.5` | `generate_document` | description_changed | length 1828 -&gt; 1857 |
| week 2026-48 | `4.24.81` → `4.25.5` | `generate_document` | input_schema_changed (schema_widened) | property 'layout_path' added (optional) |
| week 2026-48 | `4.24.81` → `4.25.5` | `parse_document` | input_schema_changed (schema_other) | property 'ocr_rec' changed (annotations/descriptions) |
| week 2026-48 | `4.24.81` → `4.25.5` | `redact_document` | input_schema_changed (schema_widened) | property 'use_model' added (optional) |
| week 2026-49 | `4.25.5` → `4.25.34` | `parse_document` | input_schema_changed (schema_other) | property 'charts' added (optional); property 'memos' changed (annotations/descriptions) |
| week 2026-50 | `4.25.34` → `4.25.54` | `writing_guide` | tool_added |  |
| week 2026-50 | `4.25.34` → `4.25.54` | `detect_format` | description_changed | length 103 -&gt; 108 |
| week 2026-50 | `4.25.34` → `4.25.54` | `generate_document` | input_schema_changed (schema_other) | property 'summary_fill' added (optional); property 'preset': enum values added; property 'pack_path' changed (annotations/descriptions) |
| week 2026-50 | `4.25.34` → `4.25.54` | `lint_document` | input_schema_changed (schema_other) | property 'doc_type' added (optional); property 'pack_kind' added (optional); property 'pack_path' added (optional); property 'writing' added (optional); property 'file_path' changed (annotations/descriptions) |
| week 2026-50 | `4.25.34` → `4.25.54` | `parse_chunks` | input_schema_changed (schema_other) | property 'file_path' changed (annotations/descriptions) |
| week 2026-50 | `4.25.34` → `4.25.54` | `parse_document` | description_changed | length 270 -&gt; 275 |
| week 2026-50 | `4.25.34` → `4.25.54` | `parse_document` | input_schema_changed (schema_other) | property 'file_path' changed (annotations/descriptions) |
| week 2026-50 | `4.25.34` → `4.25.54` | `parse_metadata` | description_changed | length 61 -&gt; 52 |
| week 2026-50 | `4.25.34` → `4.25.54` | `patch_document` | input_schema_changed (schema_other) | property 'image_dir' added (optional); property 'edited_markdown' changed (annotations/descriptions) |


