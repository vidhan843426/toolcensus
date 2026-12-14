# `ssh-mcp`

| | |
|---|---|
| Latest observed version | `2.33.0` |
| Status | ok |
| Weekly downloads | 17116 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:d27cd2b5c20940af` |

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
| `direct_dependency_count` | 10 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 36 |
| `median_days_between_releases` | 1.49 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (16)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `close-session` | destructiveHint | yes | no | `5afd80a19fc2` |
| `destructive-command` | destructiveHint | yes | no | `5faf338dc882` |
| `list-connections` | readOnlyHint | no | no | `ffa243924deb` |
| `list-sessions` | readOnlyHint | no | no | `df0808582178` |
| `open-session` | — | yes | no | `d23cfd07871f` |
| `privileged-command` | destructiveHint | yes | no | `71a095eed4cc` |
| `read-command` | readOnlyHint | yes | no | `9aa9014b107b` |
| `read-session-output` | readOnlyHint | yes | no | `effa976f34c7` |
| `reload-config` | destructiveHint | no | no | `8bcb52f30c5c` |
| `run-command` | destructiveHint | yes | no | `9e1a8618dd51` |
| `sftp-download` | readOnlyHint | yes | no | `2beb36893ff8` |
| `sftp-download-file` | destructiveHint | yes | no | `0ec40a0a64b6` |
| `sftp-list` | readOnlyHint | yes | no | `513abf5a13e0` |
| `sftp-upload` | destructiveHint | yes | no | `7ceaea8ffd94` |
| `sftp-upload-file` | destructiveHint | yes | no | `c2a3a43e0969` |
| `signal-process` | destructiveHint | yes | no | `5d0629f5b31b` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-47 | `2.23.1` → `2.26.0` | `open-session` | input_schema_changed (schema_widened) | property 'ttlMs' added (optional) |
| week 2026-50 | `2.29.0` → `2.31.1` | `close-session` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `destructive-command` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `list-connections` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `list-sessions` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `open-session` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `privileged-command` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `read-command` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `read-session-output` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `reload-config` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `run-command` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `sftp-download` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `sftp-download-file` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `sftp-list` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `sftp-upload` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `sftp-upload-file` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `2.29.0` → `2.31.1` | `signal-process` | input_schema_changed (schema_other) | schema changed |
| week 2026-51 | `2.31.1` → `2.33.0` | `sftp-download` | description_changed | length 48 -&gt; 262 |


