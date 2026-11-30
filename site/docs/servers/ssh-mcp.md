# `ssh-mcp`

| | |
|---|---|
| Latest observed version | `2.29.0` |
| Status | ok |
| Weekly downloads | 15588 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:78ef10ecaa476b85` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 1 of 16 tools.
    - Consider `additionalProperties: false` on the input schema of 15 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 9 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 37 |
| `median_days_between_releases` | 1.17 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (16)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `close-session` | destructiveHint | yes | no | `a78ba6e9da61` |
| `destructive-command` | destructiveHint | yes | no | `95967cbdab6a` |
| `list-connections` | readOnlyHint | no | no | `fc9c5b77d9ee` |
| `list-sessions` | readOnlyHint | no | no | `c092d6f94585` |
| `open-session` | — | yes | no | `bd23a5cca7cd` |
| `privileged-command` | destructiveHint | yes | no | `f832e0781dbf` |
| `read-command` | readOnlyHint | yes | no | `c1b2859faadb` |
| `read-session-output` | readOnlyHint | yes | no | `e0197ad018e7` |
| `reload-config` | destructiveHint | no | no | `8ff96ebebc1f` |
| `run-command` | destructiveHint | yes | no | `579e74bf2391` |
| `sftp-download` | readOnlyHint | yes | no | `9879e4081f06` |
| `sftp-download-file` | destructiveHint | yes | no | `fbee320ba295` |
| `sftp-list` | readOnlyHint | yes | no | `c167f5eaa480` |
| `sftp-upload` | destructiveHint | yes | no | `5ecd8b5eff7a` |
| `sftp-upload-file` | destructiveHint | yes | no | `7989e12e0e82` |
| `signal-process` | destructiveHint | yes | no | `9a867fc710ea` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-47 | `2.23.1` → `2.26.0` | `open-session` | input_schema_changed (schema_widened) | property 'ttlMs' added (optional) |


