# `@cloudbase/cloudbase-mcp`

| | |
|---|---|
| Latest observed version | `2.38.4` |
| Status | ok |
| Weekly downloads | 14529 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.TencentCloudBase/cloudbase-mcp |
| Surface hash | `sha256:ca5491b6a135c933` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 40 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 0 |
| `maintainer_count` | 16 |
| `releases_last_90d` | 25 |
| `median_days_between_releases` | 1.06 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (40)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `auth` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `bc69e2a26b75` |
| `callCloudApi` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e8727ddf4cab` |
| `deployApply` | destructiveHint, openWorldHint, readOnlyHint | no | no | `2cbfbe197125` |
| `deployBuild` | destructiveHint, openWorldHint, readOnlyHint | no | no | `6aafb1f30e27` |
| `deployPlan` | destructiveHint, openWorldHint, readOnlyHint | no | no | `df7e9861a393` |
| `downloadTemplate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a94a8a2bfe76` |
| `envDomainManagement` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c97a301ff342` |
| `manageAppAuth` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `89ccd47d33cf` |
| `manageApps` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `65500d97e8ed` |
| `manageCloudRun` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `926858b157da` |
| `manageDataModel` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `b88824712378` |
| `manageEnv` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e86d3550b1ca` |
| `manageFunctions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0b0fbf5f30c4` |
| `manageGateway` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `50ccc1740573` |
| `manageHosting` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e275937f6a1b` |
| `manageLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d602125140b2` |
| `manageMysqlDatabase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b07cf3e910a1` |
| `managePermissions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `745a70749565` |
| `managePgDatabase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `78af8bc51aef` |
| `manageStorage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6c8af8060cb1` |
| `modifyDataModel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6f2b12bba1e8` |
| `prepareFeedback` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `589c283106a8` |
| `queryAppAuth` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `e2c2a45dd0e1` |
| `queryApps` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `a5703f1eccba` |
| `queryCloudRun` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `16d473a1d51c` |
| `queryEnv` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `8b7cb5763ccd` |
| `queryFunctions` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `0755e453a4ef` |
| `queryGateway` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `7900b38e0e75` |
| `queryHosting` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `b4d755024ed8` |
| `queryLogs` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `9fe5fdff418f` |
| `queryMysqlDatabase` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `1e8c8926328a` |
| `queryPermissions` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `29c3c08e8cb5` |
| `queryPgDatabase` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `1a652d530be2` |
| `queryPgStorage` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `3ffed9bfb050` |
| `queryStorage` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `9772e71e16b1` |
| `readNoSqlDatabaseContent` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `4b01827c6431` |
| `readNoSqlDatabaseStructure` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `cffc3af999ef` |
| `searchKnowledgeBase` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `5e49dff59b3f` |
| `writeNoSqlDatabaseContent` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `cc439e6b3632` |
| `writeNoSqlDatabaseStructure` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `926c2fa53c02` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-46 | `2.36.2` → `2.37.5` | `auth` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `callCloudApi` | input_schema_changed (schema_other) | additionalProperties loosened; property 'params' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `deployApply` | input_schema_changed (schema_other) | additionalProperties loosened; property 'concurrency': maximum added; property 'only': maxItems added; property 'skip': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `deployBuild` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `deployPlan` | input_schema_changed (schema_other) | additionalProperties loosened; property 'only': maxItems added; property 'skip': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `downloadTemplate` | description_changed | length 1073 -&gt; 1053 |
| week 2026-46 | `2.36.2` → `2.37.5` | `downloadTemplate` | input_schema_changed (schema_other) | additionalProperties loosened; property 'ide': enum values removed |
| week 2026-46 | `2.36.2` → `2.37.5` | `envDomainManagement` | input_schema_changed (schema_other) | additionalProperties loosened; property 'domains': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageAgents` | input_schema_changed (schema_other) | additionalProperties loosened; property 'params' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageAppAuth` | input_schema_changed (schema_other) | additionalProperties loosened; property 'expireIn': maximum added; property 'config' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageApps` | input_schema_changed (schema_other) | additionalProperties loosened; property 'ignore': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageCloudRun` | input_schema_changed (schema_other) | additionalProperties loosened; property 'subnetIds': maxItems added; property 'agentConfig' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageDataModel` | input_schema_changed (schema_other) | additionalProperties loosened; property 'names': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageEnv` | input_schema_changed (schema_other) | additionalProperties loosened; property 'domains': maxItems added; property 'resources': maxItems added; property 'externalStorage' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageFunctions` | input_schema_changed (schema_other) | additionalProperties loosened; property 'layers': maxItems added; property 'runtimes': maxItems added; property 'triggers': maxItems added; property 'contentPath' changed (annotations/descriptions); property 'vpc': type changed |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageGateway` | input_schema_changed (schema_other) | additionalProperties loosened; property 'targets': maxItems added; property 'domainExtension': type changed |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageHosting` | input_schema_changed (schema_other) | additionalProperties loosened; property 'files': maxItems added; property 'routingRules': maxItems added; property 'domainConfig' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageLogs` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageMysqlDatabase` | input_schema_changed (schema_other) | additionalProperties loosened; property 'statements': maxItems added; property 'dbInstance' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `managePermissions` | input_schema_changed (schema_other) | additionalProperties loosened; property 'memberUids': maxItems added; property 'policies': maxItems added; property 'policyIds': maxItems added; property 'roleIds': maxItems added; property 'uids': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `managePgDatabase` | description_changed | length 252 -&gt; 561 |
| week 2026-46 | `2.36.2` → `2.37.5` | `managePgDatabase` | input_schema_changed (schema_other) | property 'connectionPool' added (optional); property 'maxBytesPerSecond' added (optional); property 'maxChannelsPerClient' added (optional); property 'maxConcurrentUsers' added (optional); property 'maxEventsPerSecond' added (optional); property 'maxJoinsPerSecond' added (optional); property 'maxPayloadSizeInKB' added (optional); property 'maxPresenceEventsPerSecond' added (optional); property 'p… |
| week 2026-46 | `2.36.2` → `2.37.5` | `manageStorage` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `modifyDataModel` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `prepareFeedback` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryAgents` | input_schema_changed (schema_other) | additionalProperties loosened; property 'params' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryAppAuth` | input_schema_changed (schema_other) | additionalProperties loosened; property 'pageNumber': maximum added; property 'pageSize': maximum added |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryApps` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryCloudRun` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryEnv` | description_changed | length 2373 -&gt; 2567 |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryEnv` | input_schema_changed (schema_other) | additionalProperties loosened; property 'period': enum constraint removed; property 'fields': maxItems added; property 'limit': maximum added; property 'offset': maximum added; property 'type': maxItems added; property 'needUsageDetails' changed (annotations/descriptions); property 'period': type changed |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryFunctions` | input_schema_changed (schema_other) | additionalProperties loosened; property 'order': enum constraint added; property 'orderBy': enum constraint added |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryGateway` | input_schema_changed (schema_other) | additionalProperties loosened; property 'limit': maximum added; property 'offset': maximum added |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryHosting` | input_schema_changed (schema_other) | additionalProperties loosened; property 'domains': maxItems added; property 'maxKeys': maximum added; property 'prefix' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryLogs` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryMysqlDatabase` | input_schema_changed (schema_other) | additionalProperties loosened; property 'keyWords': maxItems added; property 'logLevels': maxItems added; property 'dbInstance' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryPermissions` | input_schema_changed (schema_other) | additionalProperties loosened; property 'resourceIds': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryPgDatabase` | description_changed | length 88 -&gt; 351 |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryPgDatabase` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryPgStorage` | input_schema_changed (schema_other) | additionalProperties loosened; property 'objectKeys': maxItems added; property 'objects': maxItems added |
| week 2026-46 | `2.36.2` → `2.37.5` | `queryStorage` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `readNoSqlDatabaseContent` | input_schema_changed (schema_other) | additionalProperties loosened; property 'projection' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `readNoSqlDatabaseStructure` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-46 | `2.36.2` → `2.37.5` | `searchKnowledgeBase` | input_schema_changed (schema_other) | additionalProperties loosened; property 'apiName' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `writeNoSqlDatabaseContent` | input_schema_changed (schema_other) | additionalProperties loosened; property 'documents': maxItems added; property 'query' changed (annotations/descriptions) |
| week 2026-46 | `2.36.2` → `2.37.5` | `writeNoSqlDatabaseStructure` | input_schema_changed (schema_other) | additionalProperties loosened; property 'updateOptions' changed (annotations/descriptions) |
| week 2026-47 | `2.37.5` → `2.37.7` | `deployApply` | description_changed | length 870 -&gt; 1211 |
| week 2026-47 | `2.37.5` → `2.37.7` | `deployBuild` | description_changed | length 454 -&gt; 542 |
| week 2026-47 | `2.37.5` → `2.37.7` | `deployPlan` | description_changed | length 652 -&gt; 1076 |
| week 2026-47 | `2.37.5` → `2.37.7` | `managePermissions` | description_changed | length 2324 -&gt; 2363 |
| week 2026-47 | `2.37.5` → `2.37.7` | `queryPermissions` | description_changed | length 1167 -&gt; 1225 |
| week 2026-48 | `2.37.7` → `2.37.9` | `manageAppAuth` | description_changed | length 677 -&gt; 705 |
| week 2026-48 | `2.37.7` → `2.37.9` | `manageFunctions` | input_schema_changed (schema_other) | property 'replaceAll' added (optional); property 'dryRun' changed (annotations/descriptions) |
| week 2026-51 | `2.38.3` → `2.38.4` | `manageFunctions` | input_schema_changed (schema_other) | property 'code' changed (annotations/descriptions) |
| week 2026-51 | `2.38.3` → `2.38.4` | `queryFunctions` | description_changed | length 1464 -&gt; 1571 |
| week 2026-51 | `2.38.3` → `2.38.4` | `queryFunctions` | input_schema_changed (schema_other) | property 'functionName' changed (annotations/descriptions) |


