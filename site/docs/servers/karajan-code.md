# `karajan-code`

| | |
|---|---|
| Latest observed version | `5.43.0` |
| Status | ok |
| Weekly downloads | 13682 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:37934a1721f0f296` |

!!! tip "Improvement hints"
    - Consider whether the install-time script(s) (postinstall) are necessary; many users install with `--ignore-scripts`.
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 17 of 17 tools.
    - Consider `additionalProperties: false` on the input schema of 17 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | True |
| `install_scripts` | ['postinstall'] |
| `direct_dependency_count` | 24 |
| `maintainer_count` | 1 |
| `releases_last_90d` | 131 |
| `median_days_between_releases` | 0.34 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (17)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `kj_agents` | — | no | no | `ad2b625ed244` |
| `kj_audit` | — | no | no | `5bb7909250df` |
| `kj_board` | — | no | no | `21ca56f0b179` |
| `kj_clean` | — | no | no | `695faed4ef02` |
| `kj_code` | — | no | no | `30908ed3e7f0` |
| `kj_config` | — | no | no | `cf2da2804bed` |
| `kj_discover` | — | no | no | `3a86210f5bca` |
| `kj_doctor` | — | no | no | `6be81dc23349` |
| `kj_hu` | — | yes | no | `7e805ebc3ace` |
| `kj_init` | — | no | no | `c93328e38aa3` |
| `kj_preflight` | — | yes | no | `97c5885e2bb8` |
| `kj_rag_index` | — | no | no | `8a007a2b537a` |
| `kj_rag_query` | — | yes | no | `ec8487b3b692` |
| `kj_report` | — | no | no | `5b1be6a68b8e` |
| `kj_roles` | — | no | no | `8f51f94eb8c7` |
| `kj_scan` | — | no | no | `a39d6ccc6612` |
| `kj_suggest` | — | yes | no | `9b47c17a793f` |



## Change history

No tool-definition changes observed.
