# `@brave/brave-search-mcp-server`

| | |
|---|---|
| Latest observed version | `2.2.0` |
| Status | ok |
| Weekly downloads | 28826 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.brave/brave-search-mcp-server |
| Surface hash | `sha256:a93e371dc550127f` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 9 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 6 |
| `maintainer_count` | 10 |
| `releases_last_90d` | 3 |
| `median_days_between_releases` | 0.05 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (9)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `brave_answers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `761976879d0a` |
| `brave_image_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `73ac0ce74dbd` |
| `brave_llm_context` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `eea9f08b16a7` |
| `brave_local_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4de30c7b32fd` |
| `brave_news_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `77864f4b41d8` |
| `brave_place_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3e00057da890` |
| `brave_summarizer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7ab28f7960bc` |
| `brave_video_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `19136dd15bab` |
| `brave_web_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6469ca7263c7` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_answers` | tool_added |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_image_search` | output_schema_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_image_search` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_llm_context` | input_schema_changed (schema_widened) | property 'search_lang': enum values added |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_llm_context` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_local_search` | input_schema_changed (schema_other) | property 'search_lang': enum values added; property 'summary' changed (annotations/descriptions) |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_local_search` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_news_search` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_place_search` | description_changed | length 1390 -&gt; 1458 |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_place_search` | input_schema_changed (schema_widened) | property 'search_lang': enum values added |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_place_search` | output_schema_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_place_search` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_summarizer` | description_changed | length 903 -&gt; 1141 |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_summarizer` | input_schema_changed (schema_other) | property 'inline_references' changed (annotations/descriptions) |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_summarizer` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_video_search` | annotations_changed |  |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_web_search` | input_schema_changed (schema_other) | property 'search_lang': enum values added; property 'summary' changed (annotations/descriptions) |
| week 2026-48 | `2.1.4` → `2.2.0` | `brave_web_search` | annotations_changed |  |


