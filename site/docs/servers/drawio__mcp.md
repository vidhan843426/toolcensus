# `@drawio/mcp`

| | |
|---|---|
| Latest observed version | `1.15.2` |
| Status | ok |
| Weekly downloads | 51086 |
| Protocol version | 2025-11-25 |
| Registry entry | io.draw/mcp |
| Surface hash | `sha256:b843ae542233805b` |

!!! tip "Improvement hints"
    - Consider whether the install-time script(s) (postinstall) are necessary; many users install with `--ignore-scripts`.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 9 of 9 tools.
    - Consider `additionalProperties: false` on the input schema of 9 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | True |
| `install_scripts` | ['postinstall'] |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 16 |
| `median_days_between_releases` | 3.94 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (9)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `create_drawio_file` | — | yes | no | `0212811cfcf0` |
| `get_drawio_reference` | — | yes | no | `4b02b54b7f13` |
| `get_page` | — | yes | no | `98624d4c8242` |
| `list_pages` | — | yes | no | `ea672fd5d890` |
| `open_drawio_csv` | — | yes | no | `bed3de8a22ee` |
| `open_drawio_mermaid` | — | yes | no | `f6a9af04333e` |
| `open_drawio_xml` | — | yes | no | `02aecadd2de0` |
| `search_shapes` | — | yes | no | `45a99340eba0` |
| `set_page` | — | yes | no | `d9ba1cb5c33c` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `1.12.0` → `1.13.0` | `open_drawio_xml` | description_changed | length 2036 -&gt; 2046 |
| week 2026-50 | `1.13.1` → `1.14.0` | `create_drawio_file` | tool_added |  |
| week 2026-52 | `1.14.0` → `1.15.2` | `get_page` | description_changed | length 226 -&gt; 287 |
| week 2026-52 | `1.14.0` → `1.15.2` | `get_page` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-52 | `1.14.0` → `1.15.2` | `list_pages` | description_changed | length 289 -&gt; 384 |
| week 2026-52 | `1.14.0` → `1.15.2` | `list_pages` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |


