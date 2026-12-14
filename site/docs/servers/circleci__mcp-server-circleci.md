# `@circleci/mcp-server-circleci`

| | |
|---|---|
| Latest observed version | `0.21.0` |
| Status | ok |
| Weekly downloads | 26126 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:6eba1ff5bb6e290c` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 8 of 13 tools.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 8 |
| `maintainer_count` | 3 |
| `releases_last_90d` | 1 |
| `median_days_between_releases` | 2.02 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (13)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `config_helper` | — | no | yes | `92ad545ef0e7` |
| `download_usage_api_data` | destructiveHint | no | yes | `ba56deb17ad5` |
| `find_flaky_tests` | destructiveHint | no | yes | `f136ad33f3a3` |
| `find_underused_resource_classes` | — | no | yes | `39dcb2725df4` |
| `get_build_failure_logs` | — | no | yes | `c7d93706f730` |
| `get_job_test_results` | — | no | yes | `88000633907c` |
| `get_latest_pipeline_status` | — | no | yes | `42be09d78234` |
| `list_artifacts` | — | no | yes | `1f351f22b09b` |
| `list_component_versions` | — | no | yes | `b942c979cfc3` |
| `list_followed_projects` | — | no | yes | `f97d8c897ac9` |
| `rerun_workflow` | destructiveHint | no | yes | `accc7150da75` |
| `run_pipeline` | destructiveHint | no | yes | `ab12a23150dc` |
| `run_rollback_pipeline` | destructiveHint | no | yes | `7b78f4348792` |



## Change history

No tool-definition changes observed.
