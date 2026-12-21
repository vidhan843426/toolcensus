# `@wdio/mcp`

| | |
|---|---|
| Latest observed version | `4.3.0` |
| Status | ok |
| Weekly downloads | 14332 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:87fa5078b7834693` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 1 of 18 tools.
    - Consider `additionalProperties: false` on the input schema of 18 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 15 |
| `maintainer_count` | 3 |
| `releases_last_90d` | 18 |
| `median_days_between_releases` | 2.6 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (18)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `click_element` | destructiveHint | yes | no | `81b111a100b4` |
| `close_session` | destructiveHint | no | no | `29e7bd7930d9` |
| `enable_tools` | idempotentHint, readOnlyHint | yes | no | `066d1bffd81b` |
| `execute_script` | destructiveHint | yes | no | `fcf783620981` |
| `get_screenshot` | idempotentHint, readOnlyHint | no | no | `d06a2411424b` |
| `get_tabs` | idempotentHint, readOnlyHint | no | no | `f5948b1cb3bf` |
| `navigate` | destructiveHint, idempotentHint | yes | no | `e654f4b79130` |
| `perform_actions` | destructiveHint | yes | no | `cafd3b2b3b65` |
| `press_key` | destructiveHint | yes | no | `4a46f53afea6` |
| `query_docs` | idempotentHint, readOnlyHint | yes | no | `3725ac1c5720` |
| `save_code` | — | yes | no | `0952f4bc4479` |
| `scroll` | destructiveHint | yes | no | `8d5699412f6f` |
| `select_option` | destructiveHint | yes | no | `1b398db672f7` |
| `set_value` | destructiveHint, idempotentHint | yes | no | `ae4e6cf474ea` |
| `snapshot` | idempotentHint, readOnlyHint | no | no | `d0284df3616b` |
| `start_session` | destructiveHint | yes | no | `9e7236bcb328` |
| `switch_frame` | destructiveHint, idempotentHint | no | no | `b5ae89a0b6bd` |
| `switch_tab` | destructiveHint, idempotentHint | no | no | `0b56e6cce1e4` |



## Change history

No tool-definition changes observed.
