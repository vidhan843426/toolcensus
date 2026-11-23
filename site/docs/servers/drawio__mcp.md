# `@drawio/mcp`

| | |
|---|---|
| Latest observed version | `1.13.0` |
| Status | ok |
| Weekly downloads | 43622 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:87b99f54fb3710fa` |

!!! tip "Improvement hints"
    - Consider whether the install-time script(s) (postinstall) are necessary; many users install with `--ignore-scripts`.
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 8 of 8 tools.
    - Consider `additionalProperties: false` on the input schema of 8 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | True |
| `install_scripts` | ['postinstall'] |
| `direct_dependency_count` | 2 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 12 |
| `median_days_between_releases` | 3.94 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (8)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `get_drawio_reference` | — | yes | no | `4b02b54b7f13` |
| `get_page` | — | yes | no | `297bb916e92d` |
| `list_pages` | — | yes | no | `e93d87ebb8e1` |
| `open_drawio_csv` | — | yes | no | `bed3de8a22ee` |
| `open_drawio_mermaid` | — | yes | no | `f6a9af04333e` |
| `open_drawio_xml` | — | yes | no | `02aecadd2de0` |
| `search_shapes` | — | yes | no | `45a99340eba0` |
| `set_page` | — | yes | no | `d9ba1cb5c33c` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `1.12.0` → `1.13.0` | `open_drawio_xml` | description_changed | length 2036 -&gt; 2046 |


