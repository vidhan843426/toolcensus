# `mcp-searxng`

| | |
|---|---|
| Latest observed version | `2.14.0` |
| Status | ok |
| Weekly downloads | 20065 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:fadd6711ee047841` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 5 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 15 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 14 |
| `median_days_between_releases` | 2.16 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (5)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `reverse_image_search` | openWorldHint, readOnlyHint | yes | no | `c7b19aa217a8` |
| `searxng_instance_info` | openWorldHint, readOnlyHint | no | no | `9f4960924392` |
| `searxng_search_suggestions` | openWorldHint, readOnlyHint | yes | no | `002f54a525b9` |
| `searxng_web_search` | openWorldHint, readOnlyHint | yes | no | `ae038beead78` |
| `web_url_read` | openWorldHint, readOnlyHint | yes | no | `28d083996718` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `2.8.1` → `2.9.0` | `searxng_web_search` | input_schema_changed (schema_widened) | property 'pages' added (optional) |
| week 2026-48 | `2.10.1` → `2.11.0` | `searxng_web_search` | description_changed | length 641 -&gt; 767 |
| week 2026-52 | `2.13.0` → `2.14.0` | `reverse_image_search` | input_schema_changed (schema_widened) | property 'exclude_domains' added (optional); property 'include_domains' added (optional) |
| week 2026-52 | `2.13.0` → `2.14.0` | `searxng_web_search` | input_schema_changed (schema_widened) | property 'exclude_domains' added (optional); property 'include_domains' added (optional) |
| week 2026-52 | `2.13.0` → `2.14.0` | `web_url_read` | description_changed | length 1202 -&gt; 1489 |
| week 2026-52 | `2.13.0` → `2.14.0` | `web_url_read` | input_schema_changed (schema_widened) | property 'response_format' added (optional) |


