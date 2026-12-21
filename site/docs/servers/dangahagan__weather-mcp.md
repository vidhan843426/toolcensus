# `@dangahagan/weather-mcp`

| | |
|---|---|
| Latest observed version | `1.91.16` |
| Status | ok |
| Weekly downloads | 15997 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:e1ddb7914e3af31f` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 5 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 11 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 284 |
| `median_days_between_releases` | 0.09 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (6)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `check_service_status` | openWorldHint, readOnlyHint | no | no | `68237c7a2522` |
| `get_alerts` | openWorldHint, readOnlyHint | no | no | `bc47d689a22f` |
| `get_current_conditions` | openWorldHint, readOnlyHint | no | no | `7e8a89c6720e` |
| `get_forecast` | openWorldHint, readOnlyHint | no | no | `46742d7d49b8` |
| `get_weather_summary` | openWorldHint, readOnlyHint | no | no | `505245b10b7e` |
| `search_location` | openWorldHint, readOnlyHint | yes | no | `20fdc4ee38d9` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-50 | `1.52.0` → `1.72.0` | `get_alerts` | description_changed | length 727 -&gt; 900 |
| week 2026-51 | `1.72.0` → `1.82.6` | `get_alerts` | description_changed | length 900 -&gt; 1049 |
| week 2026-51 | `1.72.0` → `1.82.6` | `get_current_conditions` | input_schema_changed (schema_other) | property 'source' changed (annotations/descriptions) |
| week 2026-52 | `1.82.6` → `1.91.16` | `get_alerts` | description_changed | length 1049 -&gt; 1095 |


