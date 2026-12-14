# `mcp-email`

| | |
|---|---|
| Latest observed version | `1.0.1` |
| Status | ok |
| Weekly downloads | 18950 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:561a728fc152d2b7` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 7 of 7 tools.
    - Consider `additionalProperties: false` on the input schema of 6 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 6 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 1 |
| `median_days_between_releases` | 493.95 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (7)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `configure_email_server` | — | yes | no | `58c63b5c0763` |
| `get_email_content` | — | yes | no | `802fa3a270ea` |
| `get_recent_emails` | — | no | no | `9c43ce9745f7` |
| `list_supported_providers` | — | no | no | `d61c6f808f79` |
| `send_email` | — | yes | no | `e0cb8a970fd7` |
| `setup_email_account` | — | yes | no | `2962c3b28dde` |
| `test_email_connection` | — | no | no | `eb9008836d6f` |



## Change history

No tool-definition changes observed.
