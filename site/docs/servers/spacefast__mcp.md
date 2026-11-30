# `@spacefast/mcp`

| | |
|---|---|
| Latest observed version | `0.10.0` |
| Status | ok |
| Weekly downloads | 14930 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:3e85f6e4887d9cb0` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider adding a `repository` field pointing at the public source repository.
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 32 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 25 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 5 |
| `median_days_between_releases` | 4.21 |
| `repo_linked` | False |
| `registry_listed` | False |



## Tools (526)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `abandonSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2f345a524c12` |
| `abandonTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ef47d7e103cf` |
| `acceptSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `636b64a4f86c` |
| `acceptTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `78087823602d` |
| `acknowledgeSpaceContentSync` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `71d50c470eaf` |
| `addSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5cc358039a9a` |
| `addSpaceLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `93e1027fd306` |
| `addSpaceRequesterToSubteam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aa4e06cbff78` |
| `addSubTeamMember` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `49099a7e1d98` |
| `analyzeSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ab76024d5b91` |
| `appendUploadChunk` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d73cd010c01e` |
| `applyDomainDnsRecordBatch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f02e6d50546c` |
| `applySpaceRuntimeChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d94a585b724e` |
| `applySpaceTagConfig` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b0cf9bbd10d4` |
| `applyTeamTagConfig` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0a58576f081b` |
| `approveConnectorServingRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dc974b9c3c86` |
| `approveSpaceAccessRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e5f4f74236f6` |
| `approveSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bdcc99ae5eff` |
| `approveTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dfdcbedd77db` |
| `archiveSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `943532c1857d` |
| `askDocs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aa64516b1bcc` |
| `attachDomainDnsProviderZone` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `34326eff5c75` |
| `bindSpaceConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b08dab45a5d8` |
| `blockSpaceCommenter` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `178fb9d1c81d` |
| `cancelBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d3dc0cfab70f` |
| `cancelSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7a9ded8e0bf3` |
| `cancelTeamPurchase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `30d8bc84d776` |
| `cancelUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `53ba7f748dd7` |
| `checkDomainAvailabilityBatch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `64a0ab92e015` |
| `checkSpaceGrantAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fe14cc14d979` |
| `choose_space` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `0c17047091d5` |
| `clearUsageBudget` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `583fa25b7d43` |
| `cli_login` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ea0192dac3c2` |
| `closeSpaceSourceWorkspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `65016bb66556` |
| `commitSpaceSourceWorkspaceChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `82e9b7786a49` |
| `compareSpaceDeploymentVersions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2655a882f962` |
| `compare_space_deployment_versions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `da0170c809c7` |
| `compare_space_source_versions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `39ec9c31cb41` |
| `completeSpaceUserDeletion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `15c4cd71dff5` |
| `completeUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b3ec81b64ee6` |
| `computeSpaceRouting` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cb58c286724f` |
| `confirmTeamPurchase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4fc8f723db19` |
| `convertSpaceContentSource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1396bebf9d19` |
| `countPendingInvitations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `855f77e48992` |
| `createAbuseReport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `37e5577056fb` |
| `createApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7c878a5bd310` |
| `createDashboardLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9349cc5da1cd` |
| `createDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8e6b022264a4` |
| `createDomainContact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6aef8956103d` |
| `createDomainDnsRecord` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c7120dbb01a4` |
| `createDomainProviderConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9985b1493cfa` |
| `createDomainRegistrationAction` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9fb0fb0ff7f2` |
| `createFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `af6ccdbd5197` |
| `createOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `65ba2834d992` |
| `createPublish` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `b04eae50cadf` |
| `createPushRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `249ec7153b18` |
| `createSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `d67e7e5cf753` |
| `createSpaceAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a5de2860b56e` |
| `createSpaceBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5c4c9daab998` |
| `createSpaceCommentReply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f33c5e10da8f` |
| `createSpaceCommentsEmbedTicket` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `549147ce6583` |
| `createSpaceContentAdminLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `969f022b8bac` |
| `createSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dc7f008a3ce2` |
| `createSpaceGrant` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7321a3018b4f` |
| `createSpaceOpenLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `707fbe2644c2` |
| `createSpaceRealtimeToken` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b6609b7a707b` |
| `createSpaceRestApiToken` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `df39f2f800af` |
| `createSpaceSourceBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7466aeb32d1c` |
| `createSpaceSourceCommit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bc42bdd02345` |
| `createSpaceSourceCommitFromDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ce8c7e3b947f` |
| `createSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3fb5c5401a7b` |
| `createSpaceSourceEphemeralBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9b7218fa1235` |
| `createSpaceSourceEphemeralRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `75d969a91daf` |
| `createSpaceSourceImportRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `71f032cca244` |
| `createSpaceSourcePushRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `69cf36fbcf1e` |
| `createSpaceSourceTag` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ef46d2bc637b` |
| `createSpaceSourceWorkspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4915f1e3913a` |
| `createSpaceStorageObject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `895fe5664da6` |
| `createSpaceTagDebugSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e9015f21840d` |
| `createSpaceTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `efc2663a1a19` |
| `createSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6db95c302662` |
| `createSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e5ad8caf4306` |
| `createSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `47ff4bdaf685` |
| `createSpaceVersionComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `55dd2a0c0c5d` |
| `createSpaceVersionPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6fda900c4c18` |
| `createSpaceVersionVisualReview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `14bdad556f38` |
| `createSubTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed2682f3fd1c` |
| `createTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a8c254b69882` |
| `createTeamActivityExport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d60033c65533` |
| `createTeamAutoEnrollEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d6141d54b3a7` |
| `createTeamIdentityConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1dfd2ba27f7c` |
| `createTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `52cfda2d6238` |
| `createTeamLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1fe2d81bdc9f` |
| `createTeamMembershipRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fac03024c4da` |
| `createTeamMemory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0624d4bc9d92` |
| `createTeamTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1d4b6156b97f` |
| `createTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2157507c1060` |
| `createUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4488761a166e` |
| `createWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `435e2a5ddd1d` |
| `create_visual_review` | destructiveHint, openWorldHint, readOnlyHint | yes | no | `277037b6985d` |
| `decide_execution_approval` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `d90b3e107179` |
| `declineTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0e795d50be8a` |
| `deleteDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e1334771bb2` |
| `deleteDomainDnsRecord` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0c1120294801` |
| `deleteOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2cece2a56d0e` |
| `deleteSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `57a77cb17658` |
| `deleteSpaceComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1606c0bad94d` |
| `deleteSpaceCommentReply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4f4896f796e4` |
| `deleteSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `29fa3193a559` |
| `deleteSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ce3994c85024` |
| `deleteSpaceSourceBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b209390295b6` |
| `deleteSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0ec174ee524a` |
| `deleteSpaceSourceEphemeralBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b19d44e1ac4b` |
| `deleteSpaceSourceNote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bb589321dc96` |
| `deleteSpaceSourceTag` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f16124a27124` |
| `deleteSpaceStorageObject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b5086f1161b4` |
| `deleteSpaceVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9bcddd18ae5f` |
| `deleteSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `774501ac8b8f` |
| `deleteSubTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e5aa3e9ee0f` |
| `deleteTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `73488881b44a` |
| `deleteTeamAutoEnrollEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `af2e3fe7d0c0` |
| `deleteTeamLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `72a7705e8302` |
| `deleteTeamMemory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `986b3b309153` |
| `deleteTeamVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0525f3efbba6` |
| `deleteWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9249bdc72754` |
| `denyConnectorServingRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cb3b5a2a0401` |
| `denySpaceAccessRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b7a238904efb` |
| `diffSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `733a32c7c34e` |
| `diffTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6bcfb27ca422` |
| `disconnectDomainConnectLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f082a4fe51ac` |
| `downloadSpaceSourceArchive` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `84cafa2ff65d` |
| `editSpaceSourceWorkspaceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bac35461e17d` |
| `enrollTeamLabs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `89081cae3e7d` |
| `ensureTeamContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `39f54a361779` |
| `execute` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `eb1d6c7e820c` |
| `exportDomainDnsZone` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c784dce617c1` |
| `exportSpaceComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `74ba0bbcb418` |
| `exportSpaceVersionComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d877b155c2ab` |
| `finalizeSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `31a8f80d5a09` |
| `getAccount` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `e149322aa2fc` |
| `getApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2bf1edf63d0e` |
| `getBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `15fae9c7e33f` |
| `getBuildReceipt` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `434aff358194` |
| `getConnectorServingRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3f37b928a29c` |
| `getContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `0191b9709156` |
| `getDocsPage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `47c80c0ebd46` |
| `getDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `15b269b8c7d1` |
| `getDomainAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `ff1147ba71cb` |
| `getDomainDiagnostics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `703fc4c2fe45` |
| `getDomainDnsCapabilities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aa463596d946` |
| `getDomainDnsOperation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6cdf0f07d5ee` |
| `getDomainNameservers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `102f3236716b` |
| `getDomainProduct` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1d13f9a639ed` |
| `getDomainRegistration` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d5983e3d6e2c` |
| `getDomainWhois` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `1a8d77ae772e` |
| `getFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `577ed8e8d9e0` |
| `getJoinLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a3ff5c5a7222` |
| `getMe` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `57471146137b` |
| `getOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `28a3ed07265f` |
| `getOperation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `48a75513ed25` |
| `getPlanCode` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `755ad486fbaa` |
| `getPluginSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `a7bb2fdecb8f` |
| `getPricing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d8f9788dd12a` |
| `getSlugAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5d812046ae9d` |
| `getSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `55a197e543fc` |
| `getSpaceAnalytics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c4ee51083fcf` |
| `getSpaceAnalyticsProfile` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `655673bb5a39` |
| `getSpaceApplyState` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `79e45b11ba16` |
| `getSpaceClient` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `50b6a9dc1531` |
| `getSpaceCollaboration` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `918f7d591560` |
| `getSpaceComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9dd17a0959b8` |
| `getSpaceCommentsEmbedConfig` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d592e1e1be39` |
| `getSpaceCommentsLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `b657fba36869` |
| `getSpaceContentMedia` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `72cc98e39520` |
| `getSpaceContentSourceConflict` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f0a78c634254` |
| `getSpaceContentSyncStatus` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c77961a33f7e` |
| `getSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0ed54174d5cc` |
| `getSpaceCustomDomainConnectSetup` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ea6442db37e2` |
| `getSpaceCustomDomainDiagnostics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `425a589007d9` |
| `getSpaceDatabase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a4a2b061dcef` |
| `getSpaceDatabaseDump` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0fbdd80a9e31` |
| `getSpaceDatabaseExport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `47bf5b559206` |
| `getSpaceDatabaseExportPage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a13aa501875d` |
| `getSpaceDiagnostics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `11581a313b82` |
| `getSpaceEffectiveTag` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cda6fc2fbe5f` |
| `getSpaceEffectiveTags` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6cf176407ac4` |
| `getSpaceEmail` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b281ecf5997a` |
| `getSpacePlanPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d7f3a7c0821c` |
| `getSpaceRuntime` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2dc20e3b91b6` |
| `getSpaceSourceAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8e9ecda1a2c9` |
| `getSpaceSourceBlame` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d9850a5245d3` |
| `getSpaceSourceCommit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d9d842e4468e` |
| `getSpaceSourceCommitDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `55243632d615` |
| `getSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2804de1555c8` |
| `getSpaceSourceDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b4b562b042e8` |
| `getSpaceSourceFile` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e158f739af2c` |
| `getSpaceSourceNote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3740bbd88bd4` |
| `getSpaceSourceWebhookDelivery` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c6df02c5d229` |
| `getSpaceSourceWorkspaceConflicts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `df5c611acc2f` |
| `getSpaceSourceWorkspaceDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2c766b3fa209` |
| `getSpaceSourceWorkspaceStatus` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `459e4006b928` |
| `getSpaceSubjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `760e97d06c53` |
| `getSpaceTagConsentPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `91f0d97eaf8a` |
| `getSpaceTagInheritance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `278e133946ec` |
| `getSpaceTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `76658519d974` |
| `getSpaceTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0e0c32056cfb` |
| `getSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `843be25d8ee8` |
| `getSpaceTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e6c79fbcaeef` |
| `getSpaceTags` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7386dd8af9dd` |
| `getSpaceTelemetry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a23ab943f4d7` |
| `getSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `42affc0b9557` |
| `getSpaceUser` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `db45573ef984` |
| `getSpaceUsersSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9b6bfe449652` |
| `getSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `03a7170c39cc` |
| `getSpaceVersionConventionArtifactContent` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `11b7b9106723` |
| `getSpaceVersionRoutingSummary` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fc64febd328d` |
| `getSpaceVersionVisualScreenshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `26247973d4ff` |
| `getSpaceVisualPreview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c8880c1e05ab` |
| `getSpaceWorkMode` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c9eb1604f9d9` |
| `getSpaceZeroContentModel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `490d54223842` |
| `getTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `80237b9ef347` |
| `getTeamAccessDefaults` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2129b3244464` |
| `getTeamActivityExport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8657571fb27f` |
| `getTeamAgentContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `239c13f4ff88` |
| `getTeamBilling` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `036cc4c7edd3` |
| `getTeamDesignSystem` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e5884b5e6f2` |
| `getTeamDesignSystemAsset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b5c717c23e29` |
| `getTeamEntitlements` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f9e7e2ad54e0` |
| `getTeamExternalAccessSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `43dc0616b92f` |
| `getTeamExternalAccessSummary` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6e255741dd63` |
| `getTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d23375d5876a` |
| `getTeamJoinLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3541f18bdbb7` |
| `getTeamMemberOffboarding` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5b7e619eb25c` |
| `getTeamMemberSignIn` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `df246fe278df` |
| `getTeamMembershipRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c94af0c07038` |
| `getTeamPlanPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a626c68cb773` |
| `getTeamPurchase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `42833afdedc7` |
| `getTeamSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fc33ac09ff5b` |
| `getTeamSubteamUsage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `210cf5ae9323` |
| `getTeamTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `203c302b968b` |
| `getTeamTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5db0be8c15d7` |
| `getTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e1258c0a6f69` |
| `getTeamTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8ee70ebbd42a` |
| `getTrafficRuleCatalog` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `7131e7c591e7` |
| `getUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e7988678c3c4` |
| `getUsage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `077ffca1cacf` |
| `getVisualReview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fa427f105a7e` |
| `getWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cc4f093589c2` |
| `getWebhookDelivery` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `68eb9db816a2` |
| `importUploadFile` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `825f56b80089` |
| `inviteSpacePerson` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d0489b0225c4` |
| `leaveTeamLabs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3f875bc5e24f` |
| `listActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `d2b15bd74194` |
| `listAgents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `9fb7065db2cc` |
| `listApiKeys` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `73ef5c498c3f` |
| `listAuthMethods` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ab99f8b378cf` |
| `listBuildEvents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f29ed2411cf1` |
| `listBuildLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6e194e3038b6` |
| `listConnectorServingRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `fefa32db9486` |
| `listDocs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `4a29bbed3e83` |
| `listDomainConnectAuthorizations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f7df0c1567a7` |
| `listDomainConnectLinks` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7b3eaef3267e` |
| `listDomainConnectTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cb614864b5d9` |
| `listDomainContacts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `95c474984f77` |
| `listDomainDnsOperations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b13d363cfde8` |
| `listDomainDnsRecords` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed1ee3f78f5f` |
| `listDomainIdeas` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `219b3860c4e6` |
| `listDomainProducts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `1a827ee77aa7` |
| `listDomainProviderConnectionZones` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5a9e0503dc1b` |
| `listDomainProviderConnections` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `6301681bc78d` |
| `listDomainSuggestions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `737f079e5076` |
| `listDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `49dd0b7d7ba3` |
| `listFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `cc029740b301` |
| `listManagedDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `1cb6122b37b1` |
| `listMyShowAndTellSubmissions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ea26a1c602c2` |
| `listMyTeamMembershipRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `0332c0dc435b` |
| `listOAuthApps` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `01819d04441f` |
| `listOperations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `bed0a612b151` |
| `listShowAndTellEntries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `3792fa457335` |
| `listShowAndTellSubmissions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `e99561a89d32` |
| `listSpaceAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `468af00e1b66` |
| `listSpaceAccessLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f4b01ce726b8` |
| `listSpaceAccessRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b413efd8ffcb` |
| `listSpaceActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `18905afa8d91` |
| `listSpaceBuilds` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `67587182163f` |
| `listSpaceChannelHistory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c1d672dd082d` |
| `listSpaceChannels` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c8a91e5c2379` |
| `listSpaceCommentMentionable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3b63a3416412` |
| `listSpaceComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5ad74fedc823` |
| `listSpaceConnectorBindings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7e9dfd8eb7b6` |
| `listSpaceCreationDestinations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `cb9852ad6a27` |
| `listSpaceCrons` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `24cff7e76bf4` |
| `listSpaceDataSources` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `903c55235aaa` |
| `listSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cec0973e79e7` |
| `listSpaceDatabaseTables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d8369ad6b971` |
| `listSpaceDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f5bf45f9290a` |
| `listSpaceEdgeLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1bfb6f8bb70b` |
| `listSpaceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dd5a0cd3122b` |
| `listSpaceGrants` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `db73201afbb9` |
| `listSpaceLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6fc2a1ceccff` |
| `listSpacePeople` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `919a1bef5c74` |
| `listSpaceRuntimeLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ff249d2ebb72` |
| `listSpaceRuntimeRealtimeEvents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `29494869e45c` |
| `listSpaceSourceBranches` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `03e4019a3d90` |
| `listSpaceSourceCommits` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed72daec7267` |
| `listSpaceSourceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `86a56c479b8f` |
| `listSpaceSourceNotesRefs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `42c8d78d2538` |
| `listSpaceSourceTags` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dd9fb0d88ba9` |
| `listSpaceSourceWebhookDeliveries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `264a03ed818c` |
| `listSpaceSourceWorkspaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5947f7834bb2` |
| `listSpaceStorageObjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `159818a05afd` |
| `listSpaceTagActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `42e5ead3c9aa` |
| `listSpaceTagPreviewSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `014658e2f100` |
| `listSpaceTagReleases` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b07faf1f60a9` |
| `listSpaceTagRevisions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2d2835824252` |
| `listSpaceTagTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1523f5502ee8` |
| `listSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0758d1ea79b6` |
| `listSpaceTransfers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `59f70ccba076` |
| `listSpaceUserSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `53ce2fbae017` |
| `listSpaceUsers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f618941316e9` |
| `listSpaceVariables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed1217fe500f` |
| `listSpaceVersionComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `28f958753ace` |
| `listSpaceVersionConventionArtifacts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fc90eae3cef8` |
| `listSpaceVersionFileLinks` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `44c6fbf0c38f` |
| `listSpaceVersionFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cc6e47e4bac3` |
| `listSpaceVersionLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `eeb09d540dbe` |
| `listSpaceVersions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6dc0e12265cd` |
| `listSpaceZeroAbilities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6cd35c575160` |
| `listSpaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `951dfbb67754` |
| `listSubTeamMembers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d332eac01b91` |
| `listSubTeams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c5a6b3dc70e2` |
| `listTagTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `bebe3e31c461` |
| `listTeamActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2a9d6cd39233` |
| `listTeamAutoEnrollEntries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `112cc89ce006` |
| `listTeamCredits` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5f9e36af6d4f` |
| `listTeamExternalAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f55eedb15c26` |
| `listTeamExternalAccessPeople` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4d3f1df67388` |
| `listTeamExternalAccessTeams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `878b3d25d2e3` |
| `listTeamIdentityConnections` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `29fb4d0b8552` |
| `listTeamInactiveSpaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a6589637a6e8` |
| `listTeamInvitations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e6d304bd3d0` |
| `listTeamLabels` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `513aceb17721` |
| `listTeamLabs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3a1d8e1cc795` |
| `listTeamMemberSignInBlocked` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `454b6cc76f04` |
| `listTeamMembers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `358849840ac3` |
| `listTeamMembershipRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2ccf35117f47` |
| `listTeamMemories` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3852a50f9a90` |
| `listTeamSkills` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e27ae93c67fb` |
| `listTeamSpaceAccessRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `257d0548277c` |
| `listTeamSpaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `027a92c84e59` |
| `listTeamTagActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7bc1862155f7` |
| `listTeamTagPreviewSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0d3d12e0e533` |
| `listTeamTagReleases` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `28ecc53ac251` |
| `listTeamTagRevisions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `40452a19ea78` |
| `listTeamTagTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e55ba3363a7d` |
| `listTeamVariables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `08b4c1923de6` |
| `listTeams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `47cd15b6f6d3` |
| `listUsageBudgets` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `38b80dc2e3a8` |
| `listVisitorConnectionUsers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `43596281d3e0` |
| `listWebhookDeliveries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0297343baebd` |
| `listWebhooks` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `2a6466c577fb` |
| `lockDownTeamExternalAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4a23136a0121` |
| `logoutAllSpaceSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `72601382557b` |
| `markSpaceCommentRead` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `909331e3fa95` |
| `mergeSpaceSourceBranches` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `20bd5bea0252` |
| `migrateSpaceDatabase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f2da4246dc9b` |
| `moderateShowAndTellEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a82b028116e3` |
| `moveSpaceSubjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8201d631bf9e` |
| `open_space_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `18c93c0f373a` |
| `open_spacefast` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `9e3faea6d025` |
| `operation_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `80fd86937a44` |
| `patchSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a29b83309c64` |
| `patchSpaceTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `04087f62cdf4` |
| `patchTeamTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8708510aaac5` |
| `pauseSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `37e9864c4133` |
| `preflightDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `baca225cb56f` |
| `preflightSpaceBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2099742be072` |
| `prepareSpaceSourceWorkspaceUndo` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c35af5b7f9ef` |
| `promoteSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ae71184e4208` |
| `publish` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `fb46a0524c7e` |
| `purchaseDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `253fc4ec1462` |
| `rankDomainCandidates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `be580fce7f12` |
| `readSpaceComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `516243897941` |
| `readSpaceStorageObject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1bc12ba1ddc3` |
| `read_domain_app` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4ec8f97f5a92` |
| `read_execution_approval` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `8847d81a86fc` |
| `read_plugin_settings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `a99d74239366` |
| `read_space_app` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `1046649e2659` |
| `read_space_library` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `26d9cfb2e663` |
| `reconcileSpaceContentSync` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0a501a2903cf` |
| `redeemTeamCredit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6fb7890fe3ad` |
| `redeliverWebhookDelivery` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5b9c8a83b187` |
| `refreshBuildSourceUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fcd58a4b8091` |
| `refreshDomainDnsSnapshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e13293f84ccb` |
| `refreshSpaceVersionUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0961d9162f09` |
| `releaseSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b3ecf19b50f2` |
| `releaseTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `69776ad949dd` |
| `removeDomainConnectTemplate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c00f2ad097e4` |
| `removeSpaceLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d17b2426e358` |
| `removeSpacePerson` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b692ffd59ad8` |
| `removeSubTeamMember` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f5e4bf597a49` |
| `removeTeamMember` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `87b16b59da15` |
| `replaceSpaceCustomDomainDnsRecords` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `084180a2c7ee` |
| `replaceSpaceGrant` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `24c5ce904887` |
| `replaceSpacePersonRoles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cc49e040ee1b` |
| `replaceSpaceTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `35a053569f4d` |
| `replaceTeamTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a0b31c0a9f88` |
| `requestApproval` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ddba8add14fc` |
| `requestSpaceConnectorServing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `11304a80c0ef` |
| `resendSpacePersonInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c5af8ae426e8` |
| `resendTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4ad7b385d8a9` |
| `resetTeamJoinLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6c12ea209050` |
| `resolveResource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c058a24d7ed6` |
| `resolveSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `974a3708cf89` |
| `resolveSpaceContentSourceConflict` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `97bd4cbfe7b5` |
| `resolveSpaceSourceWorkspaceConflicts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `81c1ed30c76c` |
| `resolveSpaceSubject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ab859f595cc6` |
| `resolveTeamMembershipRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `72cc644962e4` |
| `restoreSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `529f9ab26324` |
| `restoreSpaceSourceWorkspaceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2ae2b4e55bc1` |
| `resumeAction` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `582e35f9a956` |
| `resumeSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6cd8674e2081` |
| `resume_execution` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4a757a9270e2` |
| `retryBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `17dad07ca9f7` |
| `retryDomainSsl` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7ad79f890d62` |
| `retrySpaceCustomDomainSsl` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `59e496ccf2e5` |
| `revokeApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9afb990a8dfa` |
| `revokeDomainConnectAuthorization` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `39ae5c9b3659` |
| `revokeDomainProviderConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dcc630247042` |
| `revokeSpaceAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e48d8501ef9c` |
| `revokeSpaceGrant` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e33d84eadd15` |
| `revokeSpaceTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9f642492394c` |
| `revokeSpaceUserSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `83b285c81cc2` |
| `revokeTeamIdentityConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1f6046d339a9` |
| `revokeTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `01b0bc6af17d` |
| `revokeTeamTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7d4f4efdec4e` |
| `revokeVisitorConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `59f3d6930e2b` |
| `rollbackSpaceTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c7846112c570` |
| `rollbackTeamTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d543df983e0e` |
| `rotateOAuthAppSecret` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2087fead85b5` |
| `rotateWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4393c19d480e` |
| `runSpaceCron` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f05ed7b3993d` |
| `search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `8ee68d50b02f` |
| `searchDocs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `02dc86e931f7` |
| `searchDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `af458368a037` |
| `searchSpaceSourceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fa5d3080c7d7` |
| `search_connector_tools` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `2da412b75894` |
| `search_space_mentions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `2c3c12dadd5f` |
| `setSpaceConnectorPublicServing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f9b727800a40` |
| `setSpaceSourceAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8566d498128d` |
| `setSpaceUserSuspended` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `72ba79b5ed8f` |
| `setSpaceVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `08524c1ee6f2` |
| `setSpaceWorkMode` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `88b71c5f98c4` |
| `setTeamAccessDefaults` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `166cd8dd8eae` |
| `setTeamVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8f985d2687cf` |
| `setUsageBudget` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8f3594504bca` |
| `setupSpaceEmail` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f9f20a97baf4` |
| `show_domains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `63e4a98f8f9c` |
| `show_space_analytics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `a7bc7a4ec86d` |
| `show_space_build_logs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `470e24775139` |
| `show_space_comments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `5ccdf16fe93c` |
| `show_space_database` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `555284bf5639` |
| `show_space_deployments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `56fb0493e780` |
| `show_space_domains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `9f99232c69f6` |
| `show_space_preview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `472671b88526` |
| `show_space_share` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `49727aa8157c` |
| `show_space_source_changes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e2f4a3f5779e` |
| `show_space_source_files` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `11b7b0626726` |
| `show_space_source_history` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `30c947d9564c` |
| `sign_in` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `220e97c0bb63` |
| `stageSpaceSourceWorkspaceChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6732ea45b217` |
| `submitEvents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5282afbb29be` |
| `submitShowAndTellEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `538cc9f7b1a3` |
| `submitSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `88a3e1893f9e` |
| `submitTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `83f2d89e3858` |
| `submitVisualReview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `be3a464de555` |
| `submit_visual_review` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `cc82965eedf1` |
| `syncSpaceSource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6c39d79c2272` |
| `syncSpaceSourceWorkspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed8c292d5914` |
| `unbindSpaceConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `61fc92ccfa12` |
| `unblockSpaceCommenter` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8a6e788a45b4` |
| `undoTeamDesignSystemChange` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e8256931c193` |
| `unstageSpaceSourceWorkspaceChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d5c7bf5c188b` |
| `updateApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `006264b4774f` |
| `updateDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cd43b865e0f2` |
| `updateDomainContact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d8f0b10b74c8` |
| `updateDomainDnsMode` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f83da2c7e86c` |
| `updateDomainDnsRecord` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `676be594c93a` |
| `updateDomainNameservers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3d7e36618800` |
| `updateDomainRegistration` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `25688f28d859` |
| `updateFeedbackContact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ff3c02c4dafc` |
| `updateOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1a75d18331d0` |
| `updatePluginSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `ee606b4dff06` |
| `updateSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `46bd53edb076` |
| `updateSpaceAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e00c731cff8f` |
| `updateSpaceChannel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3267766a2e4f` |
| `updateSpaceCollaboration` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1b5a5951c916` |
| `updateSpaceComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2205833ec58e` |
| `updateSpaceCommentReaction` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e58560e4b56` |
| `updateSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `483d32102743` |
| `updateSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8505e067612e` |
| `updateSpaceTagInheritance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `416dce276316` |
| `updateSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5c18e53a9499` |
| `updateSpaceTelemetry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7086c2ee1129` |
| `updateSpaceUsersSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b2a3e0cc7f72` |
| `updateSubTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7d7e0a583835` |
| `updateTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cf9b383dc289` |
| `updateTeamDesignSystem` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e93df8b1ffe4` |
| `updateTeamIdentityConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2d8b032f322f` |
| `updateTeamLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6b8897ed1e6d` |
| `updateTeamMemberRole` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `861ad5e69daf` |
| `updateTeamMemory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2c85b87ac906` |
| `updateTeamSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9862ccb7898b` |
| `updateTeamSkill` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `da2e078e1956` |
| `updateTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `78c594a6d1ad` |
| `updateWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a06f2284799b` |
| `update_plugin_settings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `596aceed9ff5` |
| `uploadSpaceBuildSourceArchive` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `64ca2a427a34` |
| `uploadTeamDesignSystemAsset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4d5dfa0dca70` |
| `validateSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `379fceb9ad05` |
| `validateSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `59479c7e4937` |
| `validateTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `75bbd080bc3d` |
| `verifyDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3b2a2c9d4fcf` |
| `verifySpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6f7262553e7e` |
| `withdrawShowAndTellEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `51ba749ad08e` |
| `writeSpaceSourceNote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cceef7cefd45` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-48 | `0.9.0` → `0.10.0` | `addSpaceRequesterToSubteam` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `approveConnectorServingRequest` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `bindSpaceConnector` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `blockSpaceCommenter` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `cancelTeamPurchase` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `clearUsageBudget` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `confirmTeamPurchase` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `countPendingInvitations` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createDomainContact` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createDomainRegistrationAction` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceAccess` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceDatabaseRows` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createTeamActivityExport` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createTeamMembershipRequest` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `deleteSpaceComment` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `deleteSpaceCommentReply` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `deleteSpaceDatabaseRows` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `denyConnectorServingRequest` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `disconnectDomainConnectLink` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getConnectorServingRequest` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getDomainRegistration` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceClient` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceSubjects` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamActivityExport` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamMemberOffboarding` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamMembershipRequest` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamPurchase` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamSubteamUsage` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getUsage` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listAgents` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listConnectorServingRequests` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listDomainConnectAuthorizations` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listDomainConnectLinks` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listDomainConnectTemplates` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listDomainContacts` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listMyTeamMembershipRequests` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceAccess` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceConnectorBindings` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceDatabaseRows` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceDatabaseTables` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamCredits` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamMemberSignInBlocked` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamMembershipRequests` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamSpaceAccessRequests` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listUsageBudgets` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listVisitorConnectionUsers` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `moveSpaceSubjects` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `purchaseDomain` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `redeemTeamCredit` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `removeDomainConnectTemplate` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `requestSpaceConnectorServing` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `resolveResource` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `resolveSpaceSubject` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `resolveTeamMembershipRequest` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeDomainConnectAuthorization` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeSpaceAccess` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeVisitorConnection` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `setSpaceConnectorPublicServing` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `setUsageBudget` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_share` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `unbindSpaceConnector` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `unblockSpaceCommenter` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateDomainContact` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateFeedbackContact` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSpaceAccess` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSpaceDatabaseRows` | tool_added |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceMachineCredential` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpacePasswordCredential` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceShareLink` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceUsage` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamUsage` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceMachineCredentials` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpacePasswordCredentials` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceShareLinks` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeSpaceMachineCredential` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeSpacePasswordCredential` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeSpaceShareLink` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `rotateSpaceMachineCredential` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `rotateSpacePasswordCredential` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSpaceShareLink` | tool_removed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `approveSpaceAccessRequest` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `checkSpaceGrantAccess` | input_schema_changed (schema_other) | property 'path': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `compareSpaceDeploymentVersions` | description_changed | length 231 -&gt; 405 |
| week 2026-48 | `0.9.0` → `0.10.0` | `compare_space_deployment_versions` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `compare_space_source_versions` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `createApiKey` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createFeedback` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createPublish` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createPushRemote` | description_changed | length 528 -&gt; 701 |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpace` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceBuild` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceCommentsEmbedTicket` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceGrant` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceOpenLink` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceTransfer` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceVersion` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceVersionComment` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceVersionPreviewSession` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSpaceVersionVisualReview` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSubTeam` | description_changed | length 294 -&gt; 387 |
| week 2026-48 | `0.9.0` → `0.10.0` | `createSubTeam` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createTeam` | description_changed | length 138 -&gt; 310 |
| week 2026-48 | `0.9.0` → `0.10.0` | `createTeam` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `createWebhook` | description_changed | length 139 -&gt; 300 |
| week 2026-48 | `0.9.0` → `0.10.0` | `create_visual_review` | input_schema_changed (schema_other) | property 'landingPath': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `create_visual_review` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getMe` | input_schema_changed (schema_other) | additionalProperties loosened; property 'teamId' removed |
| week 2026-48 | `0.9.0` → `0.10.0` | `getPlanCode` | description_changed | length 143 -&gt; 248 |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceEmail` | description_changed | length 115 -&gt; 238 |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceTelemetry` | description_changed | length 175 -&gt; 155 |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceVersion` | input_schema_changed (schema_other) | property 'versionId' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceVersionVisualScreenshot` | input_schema_changed (schema_other) | property 'landingPath': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `getSpaceVisualPreview` | input_schema_changed (schema_other) | property 'landingPath': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamAccessDefaults` | description_changed | length 262 -&gt; 336 |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamBilling` | description_changed | length 71 -&gt; 344 |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamBilling` | input_schema_changed (schema_widened) | property 'refreshPaymentMethod' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamJoinLink` | annotations_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamMemberSignIn` | description_changed | length 184 -&gt; 428 |
| week 2026-48 | `0.9.0` → `0.10.0` | `getTeamSettings` | input_schema_changed (schema_other) | property 'includeInfra' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `inviteSpacePerson` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `listActivity` | description_changed | length 110 -&gt; 316 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listDomains` | input_schema_changed (schema_widened) | property 'query' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceActivity` | description_changed | length 54 -&gt; 361 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceCommentMentionable` | description_changed | length 105 -&gt; 143 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceCommentMentionable` | input_schema_changed (schema_widened) | property 'query' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceComments` | input_schema_changed (schema_other) | property 'pagePath': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceEdgeLogs` | description_changed | length 601 -&gt; 762 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceLogs` | description_changed | length 66 -&gt; 94 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceSourceBranches` | description_changed | length 110 -&gt; 284 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceSourceCommits` | description_changed | length 158 -&gt; 332 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceSourceNotesRefs` | description_changed | length 63 -&gt; 237 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceSourceTags` | description_changed | length 91 -&gt; 265 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceSourceWorkspaces` | description_changed | length 235 -&gt; 409 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceVersionComments` | input_schema_changed (schema_other) | property 'pagePath': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaceZeroAbilities` | description_changed | length 293 -&gt; 291 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaces` | description_changed | length 117 -&gt; 329 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSpaces` | input_schema_changed (schema_widened) | property 'via' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `listSubTeams` | description_changed | length 80 -&gt; 196 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamActivity` | description_changed | length 68 -&gt; 261 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamExternalAccess` | input_schema_changed (schema_widened) | property 'contact' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamSpaces` | description_changed | length 60 -&gt; 119 |
| week 2026-48 | `0.9.0` → `0.10.0` | `listTeamSpaces` | input_schema_changed (schema_widened) | property 'archived' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `listWebhooks` | input_schema_changed (schema_widened) | property 'teamId' added (optional) |
| week 2026-48 | `0.9.0` → `0.10.0` | `mergeSpaceSourceBranches` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `moderateShowAndTellEntry` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `open_space_file` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `open_spacefast` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `operation_status` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `promoteSpaceVersion` | description_changed | length 520 -&gt; 478 |
| week 2026-48 | `0.9.0` → `0.10.0` | `promoteSpaceVersion` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `publish` | description_changed | length 2564 -&gt; 2338 |
| week 2026-48 | `0.9.0` → `0.10.0` | `publish` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `rankDomainCandidates` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `read_domain_app` | description_changed | length 91 -&gt; 97 |
| week 2026-48 | `0.9.0` → `0.10.0` | `read_domain_app` | input_schema_changed (schema_other) | property 'request' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `read_domain_app` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `read_space_app` | input_schema_changed (schema_other) | property 'request' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `read_space_app` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `read_space_library` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `replaceSpaceGrant` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `replaceSpacePersonRoles` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `requestApproval` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `revokeTeamIdentityConnection` | description_changed | length 177 -&gt; 102 |
| week 2026-48 | `0.9.0` → `0.10.0` | `searchDocs` | description_changed | length 307 -&gt; 420 |
| week 2026-48 | `0.9.0` → `0.10.0` | `searchDomains` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `searchSpaceSourceFiles` | description_changed | length 118 -&gt; 292 |
| week 2026-48 | `0.9.0` → `0.10.0` | `search_space_mentions` | description_changed | length 95 -&gt; 109 |
| week 2026-48 | `0.9.0` → `0.10.0` | `search_space_mentions` | input_schema_changed (schema_other) | property 'query' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `search_space_mentions` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `setTeamAccessDefaults` | description_changed | length 1105 -&gt; 1689 |
| week 2026-48 | `0.9.0` → `0.10.0` | `setTeamAccessDefaults` | input_schema_changed (schema_other) | property 'X-Spacefast-Continuation-Token' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `setupSpaceEmail` | description_changed | length 270 -&gt; 354 |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_domains` | description_changed | length 530 -&gt; 534 |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_domains` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_analytics` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_build_logs` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_comments` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_database` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_deployments` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_domains` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_preview` | input_schema_changed (schema_other) | property 'path': maxLength changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_source_changes` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_source_files` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `show_space_source_history` | other_changed | title or other top-level field changed |
| week 2026-48 | `0.9.0` → `0.10.0` | `submitEvents` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `submitVisualReview` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `submit_visual_review` | input_schema_changed (schema_other) | property 'batch' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `submit_visual_review` | output_schema_changed |  |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateApiKey` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateDomainDnsMode` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateDomainRegistration` | description_changed | length 627 -&gt; 2212 |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateDomainRegistration` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSpace` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSpaceTelemetry` | description_changed | length 256 -&gt; 244 |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSpaceUsersSettings` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSubTeam` | description_changed | length 73 -&gt; 125 |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateSubTeam` | input_schema_changed (schema_other) | property 'body' no longer required; property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateTeamDesignSystem` | description_changed | length 1109 -&gt; 1212 |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateTeamDesignSystem` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateTeamIdentityConnection` | description_changed | length 406 -&gt; 331 |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateTeamSettings` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-48 | `0.9.0` → `0.10.0` | `updateWebhook` | description_changed | length 177 -&gt; 338 |


