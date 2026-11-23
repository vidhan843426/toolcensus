# `@flisk-sh/flisk`

| | |
|---|---|
| Latest observed version | `1.4.73` |
| Status | ok |
| Weekly downloads | 15508 |
| Protocol version | 2025-06-18 |
| Registry entry | io.github.flisk-sh/flisk |
| Surface hash | `sha256:99aa6f127407e439` |



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 1 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 84 |
| `median_days_between_releases` | 0.16 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (24)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `agent_list` | openWorldHint, readOnlyHint | no | yes | `926055bb2697` |
| `agent_sessions` | openWorldHint, readOnlyHint | yes | yes | `e4a739ba28a8` |
| `config_explain` | openWorldHint, readOnlyHint | yes | yes | `04599f0ef6c6` |
| `config_regenerate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `a0ebbd5e9d4a` |
| `config_verify` | openWorldHint, readOnlyHint | no | yes | `26d440959022` |
| `doctor` | openWorldHint, readOnlyHint | no | yes | `3e291221133a` |
| `down` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `32d8f610434c` |
| `logs` | openWorldHint, readOnlyHint | no | yes | `6b0c5272951f` |
| `network_list` | openWorldHint, readOnlyHint | no | yes | `13d1ee05cd53` |
| `project_eject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `6976134e86ac` |
| `project_import` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `34d63285229e` |
| `project_info` | openWorldHint, readOnlyHint | no | yes | `324ac177d3f8` |
| `project_init` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `bfb8d4ae2d80` |
| `project_templates` | openWorldHint, readOnlyHint | no | yes | `425884d01029` |
| `resource_create` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `c8e083e4ad2d` |
| `resource_list` | openWorldHint, readOnlyHint | no | yes | `4bdb797a5926` |
| `resource_restart` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `cdabf4a5c495` |
| `resource_run` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `b45829d652ad` |
| `runtime_check` | openWorldHint, readOnlyHint | no | yes | `47a9a118833e` |
| `stack_assign` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4c3fb22fc4a7` |
| `stack_list` | openWorldHint, readOnlyHint | no | yes | `ddfe9a48b251` |
| `status` | openWorldHint, readOnlyHint | no | yes | `a77993fe2c84` |
| `tool_add` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `74f403170b01` |
| `up` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `224569dd0e32` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `1.4.67` → `1.4.73` | `doctor` | description_changed | length 330 -&gt; 636 |
| week 2026-48 | `1.4.67` → `1.4.73` | `doctor` | input_schema_changed (schema_widened) | property 'problemsOnly' added (optional) |
| week 2026-48 | `1.4.67` → `1.4.73` | `logs` | description_changed | length 317 -&gt; 803 |
| week 2026-48 | `1.4.67` → `1.4.73` | `logs` | input_schema_changed (schema_widened) | property 'after' added (optional); property 'source' added (optional); property 'unhealthy' added (optional) |
| week 2026-48 | `1.4.67` → `1.4.73` | `project_templates` | description_changed | length 262 -&gt; 285 |
| week 2026-48 | `1.4.67` → `1.4.73` | `resource_list` | description_changed | length 298 -&gt; 328 |
| week 2026-48 | `1.4.67` → `1.4.73` | `resource_restart` | description_changed | length 629 -&gt; 881 |
| week 2026-48 | `1.4.67` → `1.4.73` | `resource_restart` | input_schema_changed (schema_widened) | property 'waitSeconds' added (optional) |
| week 2026-48 | `1.4.67` → `1.4.73` | `status` | description_changed | length 446 -&gt; 666 |
| week 2026-48 | `1.4.67` → `1.4.73` | `status` | input_schema_changed (schema_widened) | property 'stack' added (optional); property 'unhealthy' added (optional) |
| week 2026-48 | `1.4.67` → `1.4.73` | `tool_add` | input_schema_changed (schema_other) | property 'tool' changed (annotations/descriptions) |
| week 2026-48 | `1.4.67` → `1.4.73` | `up` | description_changed | length 244 -&gt; 573 |
| week 2026-48 | `1.4.67` → `1.4.73` | `up` | input_schema_changed (schema_other) | property 'envFile' added (optional); property 'profile' added (optional); property 'waitForReady' added (optional); property 'waitSeconds' changed (annotations/descriptions) |


