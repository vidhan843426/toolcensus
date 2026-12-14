# `mcp-searxng`

| | |
|---|---|
| Latest observed version | `2.13.0` |
| Status | ok |
| Weekly downloads | 17251 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:8660c85610449f1c` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 5 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 14 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 13 |
| `median_days_between_releases` | 2.15 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (5)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `reverse_image_search` | openWorldHint, readOnlyHint | yes | no | `2ec159f09a43` |
| `searxng_instance_info` | openWorldHint, readOnlyHint | no | no | `9f4960924392` |
| `searxng_search_suggestions` | openWorldHint, readOnlyHint | yes | no | `002f54a525b9` |
| `searxng_web_search` | openWorldHint, readOnlyHint | yes | no | `b21e98d013a5` |
| `web_url_read` | openWorldHint, readOnlyHint | yes | no | `4d765a61d29e` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `2.8.1` → `2.9.0` | `searxng_web_search` | input_schema_changed (schema_widened) | property 'pages' added (optional) |
| week 2026-48 | `2.10.1` → `2.11.0` | `searxng_web_search` | description_changed | length 641 -&gt; 767 |


