# `@modelcontextprotocol/server-filesystem`

| | |
|---|---|
| Latest observed version | `2.5.0` |
| Status | ok |
| Weekly downloads | 1269663 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:a485efe93e8a4325` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 17 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 6 |
| `releases_last_90d` | 11 |
| `median_days_between_releases` | 7.79 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (18)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `append_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6ae8b2cb5e21` |
| `copy_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `9acfaef32ae2` |
| `create_directory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `fd9b667e92be` |
| `delete_directory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ad043f77c357` |
| `delete_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `65ae61877a54` |
| `directory_tree` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `16c06e9c19fb` |
| `edit_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a0c4132436e5` |
| `get_file_info` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0e61fbcad27f` |
| `list_allowed_directories` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f3b56bff4ea4` |
| `list_directory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3b4bbbd0e1b4` |
| `list_directory_with_sizes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `994278959c11` |
| `move_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `15171f38a47a` |
| `read_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0e9babed8e13` |
| `read_media_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `764a0cefb130` |
| `read_multiple_files` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c7f1382cbb9e` |
| `read_text_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `624e8abbfc4c` |
| `search_files` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b5115581be44` |
| `write_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `46079661b497` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `2.0.1` → `2.1.0` | `get_file_info` | description_changed | length 296 -&gt; 312 |
| week 2026-46 | `2.1.0` → `2.2.0` | `append_file` | tool_added |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `copy_file` | tool_added |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `directory_tree` | description_changed | length 360 -&gt; 474 |
| week 2026-46 | `2.1.0` → `2.2.0` | `directory_tree` | input_schema_changed (schema_widened) | property 'depth' added (optional) |
| week 2026-46 | `2.1.0` → `2.2.0` | `directory_tree` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `edit_file` | description_changed | length 185 -&gt; 693 |
| week 2026-46 | `2.1.0` → `2.2.0` | `get_file_info` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `list_allowed_directories` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `list_directory` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `list_directory_with_sizes` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `read_file` | input_schema_changed (schema_other) | property 'head': minimum added; property 'head': maximum added; property 'tail': minimum added; property 'tail': maximum added; property 'head': type changed; property 'tail': type changed |
| week 2026-46 | `2.1.0` → `2.2.0` | `read_file` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `read_media_file` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `read_multiple_files` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `read_text_file` | input_schema_changed (schema_other) | property 'head': minimum added; property 'head': maximum added; property 'tail': minimum added; property 'tail': maximum added; property 'head': type changed; property 'tail': type changed |
| week 2026-46 | `2.1.0` → `2.2.0` | `read_text_file` | annotations_changed |  |
| week 2026-46 | `2.1.0` → `2.2.0` | `search_files` | description_changed | length 424 -&gt; 473 |
| week 2026-46 | `2.1.0` → `2.2.0` | `search_files` | annotations_changed |  |
| week 2026-47 | `2.2.0` → `2.3.0` | `append_file` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `create_directory` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `directory_tree` | input_schema_changed (schema_other) | property 'excludePatterns' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `edit_file` | input_schema_changed (schema_other) | property 'edits' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `get_file_info` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `list_directory` | description_changed | length 309 -&gt; 344 |
| week 2026-47 | `2.2.0` → `2.3.0` | `list_directory` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `list_directory_with_sizes` | description_changed | length 323 -&gt; 364 |
| week 2026-47 | `2.2.0` → `2.3.0` | `list_directory_with_sizes` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `move_file` | input_schema_changed (schema_other) | property 'destination' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `read_file` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `read_media_file` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `read_text_file` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `search_files` | input_schema_changed (schema_other) | property 'excludePatterns' changed (annotations/descriptions) |
| week 2026-47 | `2.2.0` → `2.3.0` | `write_file` | input_schema_changed (schema_other) | property 'content' changed (annotations/descriptions) |
| week 2026-50 | `2.4.1` → `2.4.2` | `edit_file` | input_schema_changed (schema_other) | property 'edits' changed (annotations/descriptions) |
| week 2026-52 | `2.4.3` → `2.5.0` | `delete_directory` | tool_added |  |
| week 2026-52 | `2.4.3` → `2.5.0` | `delete_file` | tool_added |  |
| week 2026-52 | `2.4.3` → `2.5.0` | `edit_file` | description_changed | length 693 -&gt; 769 |
| week 2026-52 | `2.4.3` → `2.5.0` | `list_directory` | description_changed | length 344 -&gt; 449 |
| week 2026-52 | `2.4.3` → `2.5.0` | `list_directory_with_sizes` | description_changed | length 364 -&gt; 469 |
| week 2026-52 | `2.4.3` → `2.5.0` | `read_file` | description_changed | length 85 -&gt; 91 |
| week 2026-52 | `2.4.3` → `2.5.0` | `read_media_file` | description_changed | length 234 -&gt; 467 |
| week 2026-52 | `2.4.3` → `2.5.0` | `read_text_file` | description_changed | length 457 -&gt; 601 |


