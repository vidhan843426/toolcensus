# `kordoc`

| | |
|---|---|
| Latest observed version | `4.25.87` |
| Status | requires_configuration |
| Weekly downloads | 115831 |
| Protocol version | — |
| Registry entry | not listed |
| Surface hash | `—` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.
    - The server did not start without configuration. Consider advertising tool definitions even when credentials are missing, so clients can inspect them before configuring.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 6 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 268 |
| `median_days_between_releases` | 0.21 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (0)

No tools observed (server closed the connection).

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


