# `@spacefast/mcp`

| | |
|---|---|
| Latest observed version | `0.19.0` |
| Status | ok |
| Weekly downloads | 58189 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:ca6db47d1c813afb` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider adding a `repository` field pointing at the public source repository.
    - Consider listing the server in the official MCP Registry.
    - Consider `additionalProperties: false` on the input schema of 33 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 13 |
| `maintainer_count` | 3 |
| `releases_last_90d` | 12 |
| `median_days_between_releases` | 3.3 |
| `repo_linked` | False |
| `registry_listed` | False |



## Tools (584)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `abandonSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5b956019b652` |
| `abandonTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1c2a2fc0ab22` |
| `acceptSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c9c920257f06` |
| `acceptTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c9b6ca69e775` |
| `acknowledgeSpaceContentSync` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7366de49be11` |
| `addSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aecfba10e0b6` |
| `addSpaceLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6ced09ee37c7` |
| `addSpaceRequesterToSubteam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `600f9b81195d` |
| `addSubTeamMember` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `560c8c13bd72` |
| `addTeamSpaceBoost` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c3fde5978159` |
| `analyzeSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f7adc534df6e` |
| `appendUploadChunk` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ac20301740b0` |
| `applyDomainDnsRecordBatch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d739355116a1` |
| `applySpaceRuntimeChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `750a5285f330` |
| `applySpaceTagConfig` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `36c45c1da074` |
| `applyTeamTagConfig` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `94e43c72a361` |
| `approveConnectorServingRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5b8d1c9c482c` |
| `approvePublicSpaceRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ebf4aec75244` |
| `approveSpaceShareRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1d78a28326ad` |
| `approveSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dbd47f1d064e` |
| `approveTeamAddition` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e284bc6e4c9c` |
| `approveTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c779e60aea01` |
| `archiveSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b22236e03a81` |
| `askDocs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `86ebb13ed87c` |
| `attachDomainDnsProviderZone` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cdf1f0d0c166` |
| `bindSpaceConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5e486af64d5f` |
| `blockSpaceCommenter` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a49943f802bf` |
| `cancelBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a1c0cc85c9fb` |
| `cancelSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fcefb4e1368a` |
| `cancelTeamPurchase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `75acf99adc90` |
| `cancelTeamSpaceBoost` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `99bf7934c427` |
| `cancelUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8b1732b9204d` |
| `checkConnectionHealth` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7fe0cf39c4f6` |
| `checkDomainAvailabilityBatch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `5cf3f0414c65` |
| `checkSpaceShare` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `65e037dd3521` |
| `choose_space` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `63f26f9adb72` |
| `clearUsageBudget` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `218bcb99ff9b` |
| `cli_login` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `1216a2e4dbed` |
| `closeSpaceSourceWorkspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3d01c90c22ca` |
| `commitSpaceSourceWorkspaceChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c8667c970e05` |
| `compareSpaceDeploymentVersions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `34e3a7501d59` |
| `compare_space_deployment_versions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7d17ecb903f5` |
| `compare_space_source_versions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ee9691e9d85d` |
| `completeUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6739ea9cba88` |
| `computeSpaceRouting` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f9dbc94945f6` |
| `confirmTeamPurchase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `49806a74a892` |
| `convertSpaceContentSource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1a21c369953c` |
| `createAbuseReport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5631dc31adf3` |
| `createApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b323f7586563` |
| `createConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a36176958d5d` |
| `createConnectorPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ddf20c32db99` |
| `createDashboardLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `23ba698c8e79` |
| `createDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c2b4ac590dc5` |
| `createDomainContact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8c0cf66dc3f6` |
| `createDomainDnsRecord` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `62f976c481d7` |
| `createDomainRegistrationAction` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1d67d546fd48` |
| `createFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ba4979860501` |
| `createOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4ed31b29091c` |
| `createPublicSpaceRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `49472db8c868` |
| `createPublish` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c68d37dbd944` |
| `createPushRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `5fc489a65288` |
| `createSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `71e86e8637ac` |
| `createSpaceBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0d83764221b3` |
| `createSpaceCommentReply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8a6cd14a05e1` |
| `createSpaceContentAdminLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `535e902731df` |
| `createSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `31694e9464f8` |
| `createSpaceDesktopApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e5f7c3023ad7` |
| `createSpaceDesktopDownloads` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cd757003af8a` |
| `createSpaceMobileApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c5d3d324e9c8` |
| `createSpaceMobileBundle` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b53f0e57d986` |
| `createSpaceOpenLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `25a65f905957` |
| `createSpaceRestApiToken` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4a44d625fdf0` |
| `createSpaceShareEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9cdbc501f2b8` |
| `createSpaceShareRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0805514cf704` |
| `createSpaceSourceBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `773fb908cdae` |
| `createSpaceSourceCommit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `056a798599e0` |
| `createSpaceSourceCommitFromDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1b9c479c173d` |
| `createSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a6f0cbd4a3d0` |
| `createSpaceSourceEphemeralBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d7267f68756c` |
| `createSpaceSourceEphemeralRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8bd926613d2b` |
| `createSpaceSourceImportRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e5b4d9cf43cb` |
| `createSpaceSourcePushRemote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a82448f23e5e` |
| `createSpaceSourceTag` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `67ed05bed2a8` |
| `createSpaceSourceWorkspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8a27e78ef9d1` |
| `createSpaceStorageObject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c40fd496bdb7` |
| `createSpaceTagDebugSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d53c71c62d2e` |
| `createSpaceTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `389149c24ef3` |
| `createSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3205cc432a39` |
| `createSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ced877de59d4` |
| `createSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f9a8c7b873ad` |
| `createSpaceVersionComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8774ff0bb7eb` |
| `createSpaceVersionPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed5b9b1b7410` |
| `createSubTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `afb325f78843` |
| `createTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c8b0a7936937` |
| `createTeamActivityExport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ab469fa0ac70` |
| `createTeamAutoEnrollEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4654ab45835e` |
| `createTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `185a5a46a7a9` |
| `createTeamLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6da8a4219777` |
| `createTeamMembershipRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `577c7395ea17` |
| `createTeamMemory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `517998fbf19b` |
| `createTeamOAuthClient` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `041430796679` |
| `createTeamTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b9f8f18f4ff7` |
| `createTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2d53b1ac3786` |
| `createUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fd34978c3475` |
| `createWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `083093780ec1` |
| `decide_execution_approval` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bfe558bd8164` |
| `declineTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b30fe9579484` |
| `deleteConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4b76cb00c9a3` |
| `deleteConnectorPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `46e1d75d043e` |
| `deleteDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `27c2a22b4279` |
| `deleteDomainDnsRecord` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `08e5072f266b` |
| `deleteOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9e84c5dd2793` |
| `deleteSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a1168b9d2a22` |
| `deleteSpaceComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bddd01bfb18f` |
| `deleteSpaceCommentReply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `16b1b894d44a` |
| `deleteSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4b378072c949` |
| `deleteSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8f25d160da80` |
| `deleteSpaceSourceBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ee4655dc7133` |
| `deleteSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0aed3f08ec24` |
| `deleteSpaceSourceEphemeralBranch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6e2a50838fa0` |
| `deleteSpaceSourceNote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e9f3b9df98aa` |
| `deleteSpaceSourceTag` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e2997ca0cbdf` |
| `deleteSpaceStorageObject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e46194b5b90` |
| `deleteSpaceVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f4d367036f20` |
| `deleteSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `29ade5dc8bc3` |
| `deleteSubTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `01bf0db07cd9` |
| `deleteTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `53144168b8ee` |
| `deleteTeamAutoEnrollEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `21d7964f8c9e` |
| `deleteTeamLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e4ec8fc763f0` |
| `deleteTeamMemory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1ecce49e5aa6` |
| `deleteTeamOAuthClient` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c0869f741381` |
| `deleteTeamVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `547b2ccb2018` |
| `deleteWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dd1ec4b9b3c0` |
| `denyConnectorServingRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ab78f7ec43e4` |
| `denyPublicSpaceRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4690e724a6e3` |
| `denySpaceShareRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3a65301df7d3` |
| `describeSpaceEditing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5f4916139ded` |
| `detectConnectorSource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e5bda79d4c73` |
| `diffSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `600c86e87bbd` |
| `diffTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ba9e9380938a` |
| `disconnectConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b3daf0b79ac6` |
| `downloadSpaceSourceArchive` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `222a2945fa3d` |
| `editSpaceSourceWorkspaceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `da4fd0e35290` |
| `endSpaceShareSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `924cf549f16c` |
| `enrollTeamLabs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cea21c7594cd` |
| `ensureTeamContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `88c2d15bc8de` |
| `execute` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `af05288edc6d` |
| `exportDomainDnsZone` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1a197439acb6` |
| `exportSpaceComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b073512f507e` |
| `exportSpaceVersionComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `acc34e121da7` |
| `finalizeSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `038ccf81087a` |
| `getAccount` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `655717823c45` |
| `getApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `04eaf9445765` |
| `getApprovalPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `60b75951d95d` |
| `getApprovalStatus` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `90cd3e55a484` |
| `getBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5867611fc1e9` |
| `getBuildReceipt` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `73fc4c36ed63` |
| `getConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `412365e8f266` |
| `getConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9271e7385f42` |
| `getConnectorCatalog` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `bd149b2d8ff7` |
| `getConnectorCredentialGuidance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7367d0cf7df9` |
| `getConnectorRun` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4bfaa67cf65c` |
| `getConnectorServingRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `144320d9f762` |
| `getContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `bd7e1362243f` |
| `getDocsPage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2b4b77c152bc` |
| `getDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8af23d46a023` |
| `getDomainAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `f16338b6ba51` |
| `getDomainDiagnostics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `66cd53ce7eb6` |
| `getDomainDnsCapabilities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7c89e52c82c8` |
| `getDomainDnsOperation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d74725c7c89d` |
| `getDomainDnsRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8cb4b5a3e146` |
| `getDomainNameservers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4f8441ea2e89` |
| `getDomainProduct` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `64ba8d75d415` |
| `getDomainRegistration` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6bdf4516ddaa` |
| `getDomainWhois` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `0c1281952c09` |
| `getEnterpriseEffectivePolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `141179053142` |
| `getFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `53d57f2a0447` |
| `getJoinLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4687af56dc30` |
| `getMe` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f70d9f86c08b` |
| `getMySettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `fa4e9c1829bc` |
| `getMySpaceAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `81e6a4b9aa86` |
| `getNamedTeamDesignSystem` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `01f9a3f8c3e6` |
| `getOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `32db044f7ef1` |
| `getOperation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d8c1762cc12e` |
| `getPlanCode` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a01e85280614` |
| `getPricing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `19566e38c806` |
| `getSlugAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `de3f37d3299f` |
| `getSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2c10843a6660` |
| `getSpaceAdditions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ef6421ba024b` |
| `getSpaceAnalytics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `644f2cc72c22` |
| `getSpaceAnalyticsProfile` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5b72b54aeac9` |
| `getSpaceApplyState` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d2f8d3b00c62` |
| `getSpaceApprovalPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `87396a028c1a` |
| `getSpaceClient` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `257b6cb9161b` |
| `getSpaceComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1e96029fe9a7` |
| `getSpaceCommentsLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `92129c46b2ac` |
| `getSpaceContentMedia` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7c79b2d9fa8f` |
| `getSpaceContentSourceConflict` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c752f566371b` |
| `getSpaceContentSyncStatus` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `860b14d303f7` |
| `getSpaceContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `667e92f91fd6` |
| `getSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `09f4e14c4c9f` |
| `getSpaceCustomDomainConnectSetup` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2e5146db255f` |
| `getSpaceCustomDomainDiagnostics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `50be06ec8b4d` |
| `getSpaceDatabase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6bdd9305cc40` |
| `getSpaceDatabaseDump` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ae15332d03ed` |
| `getSpaceDatabaseExport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `eb825b13ad8c` |
| `getSpaceDatabaseExportPage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `359c1067ea3b` |
| `getSpaceDiagnostics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1d7f518f4fd0` |
| `getSpaceEffectiveTag` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7ed7bd76d9a0` |
| `getSpaceEffectiveTags` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `00d668b39eeb` |
| `getSpaceEmail` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `42de62ae11eb` |
| `getSpaceKnowledgeBinding` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5e73599bafbb` |
| `getSpacePlanPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `af411ead86be` |
| `getSpacePublicIdentity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5adab2b5c5d5` |
| `getSpaceRuntime` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `46cba2451866` |
| `getSpaceShare` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aea5fced1bbb` |
| `getSpaceShareEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d84cd3bb0c05` |
| `getSpaceSourceAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `244a74264b1a` |
| `getSpaceSourceBlame` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `03eb5edeb1a1` |
| `getSpaceSourceCommit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d01162c46900` |
| `getSpaceSourceCommitDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e812a929b451` |
| `getSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c55860c9b2d2` |
| `getSpaceSourceDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `12373a5c045c` |
| `getSpaceSourceFile` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1ebf028e769e` |
| `getSpaceSourceNote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d40df0e7b250` |
| `getSpaceSourceWebhookDelivery` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cfcef39a202c` |
| `getSpaceSourceWorkspaceConflicts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `080e81a6215c` |
| `getSpaceSourceWorkspaceDiff` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `67a4f3c00e10` |
| `getSpaceSourceWorkspaceStatus` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4856e932077e` |
| `getSpaceStats` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6bf8d0a3ce43` |
| `getSpaceStatsReport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `62e1839839ab` |
| `getSpaceSubjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4d7f0129a7c0` |
| `getSpaceTagConsentPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `693ab96c8d92` |
| `getSpaceTagInheritance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cbed04572343` |
| `getSpaceTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9c05676247c9` |
| `getSpaceTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3b469e1fba8c` |
| `getSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f6c9d5dd802a` |
| `getSpaceTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `76c72e104aaf` |
| `getSpaceTags` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9f7a986480be` |
| `getSpaceTransfer` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `594741834f2b` |
| `getSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0de2b6d0e97f` |
| `getSpaceVersionConventionArtifactContent` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4240f259e0b6` |
| `getSpaceVersionRoutingSummary` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1f807f09e04f` |
| `getSpaceVersionSource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `936e69e3035c` |
| `getSpaceVersionVisualScreenshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `94c7760db760` |
| `getSpaceVisualPreview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c0052829a951` |
| `getSpaceZeroContentModel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c101b3cd93f5` |
| `getTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `90744e206bf0` |
| `getTeamAccessDefaults` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f89b688beb78` |
| `getTeamActivityExport` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `97a4b1947796` |
| `getTeamAdditions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ac1aeca074bf` |
| `getTeamAgentContext` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `45a16a1d5024` |
| `getTeamApprovalPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `39fc37a9d3fe` |
| `getTeamBilling` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `af22d6532264` |
| `getTeamBillingSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1713f95374d2` |
| `getTeamBillingWallet` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e631dc42535e` |
| `getTeamDesignSystem` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d4377e38717b` |
| `getTeamDesignSystemAsset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `93839b7b6233` |
| `getTeamDesignSystemMarkdown` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `175a41d7e1b2` |
| `getTeamEntitlements` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `60dfae80ac18` |
| `getTeamExternalAccessSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `237f62852faa` |
| `getTeamExternalAccessSummary` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fa02333f1ac3` |
| `getTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bd0700142e40` |
| `getTeamJoinLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4864fe25ba10` |
| `getTeamMemberOffboarding` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f09b34fa1938` |
| `getTeamMemberSignIn` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e0f191b787e2` |
| `getTeamMembershipRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7a7c184ade47` |
| `getTeamOAuthClient` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dbf21336b74d` |
| `getTeamPlanPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4a9bd8ad9a0a` |
| `getTeamPurchase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `173391bb8fb0` |
| `getTeamSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bcf008dd7f0a` |
| `getTeamSpaceBoost` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2c0d8bcf8f5f` |
| `getTeamSubteamUsage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f32b03a0dbd1` |
| `getTeamTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `72b480df9a83` |
| `getTeamTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6cf08f0a4131` |
| `getTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2c7266c71c39` |
| `getTeamTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2ee32e870568` |
| `getTrafficRuleCatalog` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `6b314fb418e1` |
| `getUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `44e767053375` |
| `getUsage` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d72c308c772e` |
| `getWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3cf77f1872fe` |
| `getWebhookDelivery` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `319f4a8507fa` |
| `importUploadFile` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `126c7bc0c7f0` |
| `leaveTeamLabs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `51c306fe9287` |
| `listActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `c373953bb936` |
| `listAgents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `cf71a00e094e` |
| `listApiKeys` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `7cb174437c78` |
| `listAuthMethods` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c01156f8920f` |
| `listBuildEvents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7e87c18a74c6` |
| `listBuildLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `83a73c639c26` |
| `listConnections` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `18d764d86f25` |
| `listConnectorPolicies` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `849dbce233f1` |
| `listConnectorRuns` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `09702efa7c9f` |
| `listConnectorServingRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `d01405e6beaa` |
| `listConnectors` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `dd97d3cef0c1` |
| `listDocs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `d0ddcb8b1b63` |
| `listDomainConnectAuthorizations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `77d9c62fabb5` |
| `listDomainConnectTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `49a415e8398b` |
| `listDomainContacts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `456ea80dfe5f` |
| `listDomainDnsHostZones` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4f4c80252dc4` |
| `listDomainDnsOperations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5e254eecbdbe` |
| `listDomainDnsRecords` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `39f19cc33369` |
| `listDomainDnsReleases` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4ce0686c7d3b` |
| `listDomainIdeas` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `207662781176` |
| `listDomainProducts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `ae9b413a7bcf` |
| `listDomainSuggestions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `078ad3df99cb` |
| `listDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `9893ef6ca672` |
| `listFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `0ac695b55556` |
| `listManagedDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `46e861f60de0` |
| `listMySettingsRevisions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `fbfafb63ae51` |
| `listMyShowAndTellSubmissions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `cb322cfd3ef0` |
| `listMyTeamInvitations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `506157f7f3e2` |
| `listMyTeamMembershipRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `3449d38677d3` |
| `listNotifications` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `a4ae7a5f0f51` |
| `listOAuthApps` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b74b079b9296` |
| `listOperations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `7a0678683743` |
| `listPublicSpaceRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ecc6f01f4221` |
| `listShowAndTellEntries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `a26d456a03f9` |
| `listShowAndTellSubmissions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `721b7e592de4` |
| `listSpaceAccessLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `400b06fad7f5` |
| `listSpaceActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8d695fbcc86c` |
| `listSpaceApprovalRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6c08d1fd2c52` |
| `listSpaceBuilds` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0ab7287527a7` |
| `listSpaceChannelHistory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4adf4b11579f` |
| `listSpaceChannels` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0c589297907d` |
| `listSpaceCommentFacets` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c65f7ee25bac` |
| `listSpaceCommentMentionable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c3f6e0559ec7` |
| `listSpaceComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f319600c2db3` |
| `listSpaceConnectorBindings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e21b9c2f5656` |
| `listSpaceContextMemories` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d3f614c3e208` |
| `listSpaceCreationDestinations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `6ac70929a769` |
| `listSpaceCrons` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `176c1282595d` |
| `listSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `28c375cab528` |
| `listSpaceDatabaseTables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e225daef89c5` |
| `listSpaceDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `73607b08269b` |
| `listSpaceEdgeLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a65bf7a84860` |
| `listSpaceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a12f6817bf3e` |
| `listSpaceLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `00b64f054fd6` |
| `listSpacePublicSpaceRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fd5f64909e18` |
| `listSpaceRuntimeLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `34323427ae0c` |
| `listSpaceRuntimeRealtimeEvents` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1135d11a6729` |
| `listSpaceShareEntries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fae486ae43fe` |
| `listSpaceShareRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b4161a5909b4` |
| `listSpaceSourceBranches` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9f304bd23ff2` |
| `listSpaceSourceCommits` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8bde9550bbfc` |
| `listSpaceSourceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6b48a01e2682` |
| `listSpaceSourceNotesRefs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d6aa0e2f0aec` |
| `listSpaceSourceTags` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c425f13efc0a` |
| `listSpaceSourceWebhookDeliveries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6296743b3191` |
| `listSpaceSourceWorkspaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c8dfe678a2e4` |
| `listSpaceStorageObjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `012ed9641462` |
| `listSpaceTagActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8fdf2700193e` |
| `listSpaceTagPreviewSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `64aca6b32021` |
| `listSpaceTagReleases` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1574cf114bb7` |
| `listSpaceTagRevisions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dd94785e9040` |
| `listSpaceTagTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9463c9d61314` |
| `listSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `21dc45485356` |
| `listSpaceTransfers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `87734a1ff980` |
| `listSpaceVariables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bb49338349b5` |
| `listSpaceVersionComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2eba1083e529` |
| `listSpaceVersionConventionArtifacts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6ae90b78fafc` |
| `listSpaceVersionFileLinks` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a02770350658` |
| `listSpaceVersionFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f5f2fb6d1d2a` |
| `listSpaceVersionLogs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3307c18d5513` |
| `listSpaceVersions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a7b7ca763d69` |
| `listSpaceZeroAbilities` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c58662332640` |
| `listSpaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `8f5548fcc561` |
| `listSubTeamMembers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `672ee29d3fb4` |
| `listSubTeams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6ccc00f0ec02` |
| `listTagTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `60955d161c94` |
| `listTeamActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `593927c32bee` |
| `listTeamApprovalRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `796785e918cc` |
| `listTeamAutoEnrollEntries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `abaf3247ea3a` |
| `listTeamCredits` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `09160bea4948` |
| `listTeamDesignSystems` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `fae6060bf35f` |
| `listTeamExternalAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0920ba595710` |
| `listTeamExternalAccessPeople` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0acc2dae7439` |
| `listTeamExternalAccessTeamConnectors` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5157ffcda7bc` |
| `listTeamExternalAccessTeams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `11fec228fd34` |
| `listTeamIdentityConnections` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `33a371bb8723` |
| `listTeamInactiveSpaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d67b14e71105` |
| `listTeamInvitations` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3dd5bd580462` |
| `listTeamLabels` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9d5b0acc489e` |
| `listTeamLabs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `a65361c917e9` |
| `listTeamMemberSignInBlocked` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ed6ae5754f28` |
| `listTeamMembers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7450736cf02b` |
| `listTeamMembershipRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c6f5164094ea` |
| `listTeamMemories` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `703160458d44` |
| `listTeamOAuthClients` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b79a2fcea72d` |
| `listTeamSkills` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b22f5c5ee0bd` |
| `listTeamSpaceAccessRequests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3f85cde721be` |
| `listTeamSpaces` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ef7cf51da9b0` |
| `listTeamTagActivity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1cc4f98e18d8` |
| `listTeamTagPreviewSessions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b294efc065dd` |
| `listTeamTagReleases` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5930fc5bb7c5` |
| `listTeamTagRevisions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ceee217a7c1e` |
| `listTeamTagTemplates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1a6b361e92eb` |
| `listTeamVariables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d5be98db2538` |
| `listTeams` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `5ca2c4d0eab5` |
| `listUsageBudgets` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `73084212471a` |
| `listVisitorConnectionUsers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3392db48305f` |
| `listWebhookDeliveries` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bf0f171876fe` |
| `listWebhooks` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `d2cd2f6847be` |
| `lockDownTeamExternalAccess` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1c9ca26e6420` |
| `markSpaceCommentRead` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3ce1ed5c9ef3` |
| `mergeSpaceSourceBranches` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ee6a1bee4e8d` |
| `migrateSpaceDatabase` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f84962e792e5` |
| `moderateShowAndTellEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `407d6c7dca54` |
| `moveSpaceSubjects` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c50476d98aba` |
| `open_space_file` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `757cd6b147b4` |
| `open_spacefast` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `a8a7b70c080b` |
| `operation_status` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `0886a2f9180e` |
| `patchSpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9500803c4ebd` |
| `patchSpaceTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7d39d7143c70` |
| `patchTeamTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8597480f86b4` |
| `pauseSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9f003a17c552` |
| `preflightDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `74645b792a5d` |
| `prepareSpaceSourceWorkspaceUndo` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7da0417f2e15` |
| `promoteSpaceVersion` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0f9ceed5b802` |
| `publish` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `46d6b7d4c10a` |
| `purchaseDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7350106796ee` |
| `rankDomainCandidates` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d123fc30ce85` |
| `readSpaceComments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `f0581b0ca400` |
| `readSpaceSourceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3cc1a084a949` |
| `readSpaceStorageObject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `506eeb1f1e95` |
| `read_domain_app` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `dac8653524ab` |
| `read_execution_approval` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a917e226c270` |
| `read_plugin_settings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `1707a5c70aca` |
| `read_space_app` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `81ef9bffd078` |
| `read_space_library` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `df81d42f70c1` |
| `reconcileSpaceContentSync` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8550b2fc3cfd` |
| `reconnectConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ee396576b495` |
| `redeemTeamCredit` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c5216a8c7737` |
| `redeliverWebhookDelivery` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `75b681d3ac3e` |
| `refreshBuildSourceUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `398e98454149` |
| `refreshConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `61a1f1dd1a05` |
| `refreshDomainDnsSnapshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e8791d91d2a6` |
| `refreshSpaceVersionUpload` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ee1a23854eac` |
| `registerConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `863400b84b4d` |
| `releaseSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `120acb3f3961` |
| `releaseTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7e9ff7cc5a55` |
| `removeDomainConnectTemplate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6b1be9a3c7aa` |
| `removeSpaceLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `20a782deb0ca` |
| `removeSpaceShareEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `11da76b2cace` |
| `removeSubTeamMember` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `859bba9c1e24` |
| `removeTeamMember` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b697505adb98` |
| `renameSpaceVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3741a50da6f2` |
| `renameTeamVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `60700b416f14` |
| `replaceSpaceCustomDomainDnsRecords` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8236961daba4` |
| `replaceSpaceTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ad2695ab1daa` |
| `replaceSpaceVariables` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e91a0c948a6a` |
| `replaceTeamTagRevisionGraph` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c9ea22942341` |
| `requestApproval` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ce213cb5749d` |
| `requestSpaceConnectorServing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `84e6be8a1e76` |
| `resendSpaceShareInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0be34250cbab` |
| `resendTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ebfb00a6bc29` |
| `resetTeamJoinLink` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `756ca2909abb` |
| `resolveConnectorPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1e6d6ad24747` |
| `resolveResource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ba36ee6226cd` |
| `resolveSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `704ac7d32fd4` |
| `resolveSpaceContentSourceConflict` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `95bb87d52950` |
| `resolveSpaceSourceWorkspaceConflicts` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `95121314a9ba` |
| `resolveSpaceSubject` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1358f889fe8a` |
| `resolveTeamMembershipRequest` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0b4fc03203a2` |
| `restoreSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0f0e3c9a5534` |
| `restoreSpaceSourceWorkspaceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4002665f3559` |
| `resumeAction` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `41b32c328c7d` |
| `resumeSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `080e545e9c6d` |
| `resume_execution` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `af22c26d0f2a` |
| `retryBuild` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `98ef6782b04f` |
| `retryDomainDnsRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4de0c0ccd825` |
| `retryDomainSsl` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9071793fed78` |
| `retrySpaceCustomDomainSsl` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e304b30e1369` |
| `revokeApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3a6e4f9d726d` |
| `revokeDomainConnectAuthorization` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4bd2df0cfc00` |
| `revokeSpaceTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2b7122186f85` |
| `revokeTeamIdentityConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5f8c24eedec9` |
| `revokeTeamInvitation` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `75ee36e3c9fe` |
| `revokeTeamTagPreviewSession` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `32d2835da0ab` |
| `revokeVisitorConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4b8e3ef90757` |
| `rollbackDomainDnsRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `867c32a0d3f5` |
| `rollbackSpaceTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9a823ff08754` |
| `rollbackTeamTagRelease` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `97f540ab979b` |
| `rotateOAuthAppSecret` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e275d28ccdbb` |
| `rotateSpaceShareSecret` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cb6bb5da3a4e` |
| `rotateTeamOAuthClientSecret` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4f49755f4ba5` |
| `rotateWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d232b1584f6c` |
| `runSpaceCron` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b95974260ad4` |
| `search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `155718326a9b` |
| `searchDocs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `81bb20152da3` |
| `searchDomains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `9b66ceef8269` |
| `searchKnowledge` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `094ac5aaaf8e` |
| `searchSpaceSourceFiles` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1eeb9d941474` |
| `search_connector_tools` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `4772f8d8065f` |
| `search_space_mentions` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `71545f5f51ba` |
| `setSpaceAddition` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `ade68856a676` |
| `setSpaceConnectorPublicServing` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b12f0be354fd` |
| `setSpaceSourceAvailability` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `addb5514fc74` |
| `setSpaceVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9b6263abc0d8` |
| `setTeamAccessDefaults` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d73b07e12dd5` |
| `setTeamAddition` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `54f89c008da7` |
| `setTeamVariable` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cf04cf97a0aa` |
| `setUsageBudget` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `020cd5e7e77c` |
| `setupSpaceEmail` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b2b42ff8a854` |
| `show_domains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `d33bb3e7893a` |
| `show_secrets` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `eb90916b40af` |
| `show_space_analytics` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3add9f5cd96a` |
| `show_space_apps` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `03efae3cd805` |
| `show_space_build_logs` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `7bb6b45f3961` |
| `show_space_comments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c0a882724ac3` |
| `show_space_database` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `29f962b06b51` |
| `show_space_deployments` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `428e163109e6` |
| `show_space_domains` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `3b7474f484f6` |
| `show_space_preview` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `274576b03b4d` |
| `show_space_share` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `50198a2cfe7d` |
| `show_space_source_changes` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `0a456320a91c` |
| `show_space_source_files` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `a8ca3f907854` |
| `show_space_source_history` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `95bdbe46c443` |
| `show_space_stats` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `739543cd5d72` |
| `sign_in` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `534edff57e72` |
| `simulateApprovalPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `8b3e442233d7` |
| `stageSpaceSourceWorkspaceChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `093f6b9408c2` |
| `submitShowAndTellEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `18fd9f44fcd3` |
| `submitSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `40a7decbd297` |
| `submitTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6337d64e6446` |
| `syncSpaceSource` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5f3499d323f7` |
| `syncSpaceSourceWorkspace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7959f4c97b6e` |
| `unbindSpaceConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `00ccfc36828e` |
| `unblockSpaceCommenter` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f09cbf30cd43` |
| `undoNamedTeamDesignSystemChange` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `605dfb6b6fd7` |
| `undoTeamDesignSystemChange` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c2d8499ff9bb` |
| `unstageSpaceSourceWorkspaceChanges` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9a6c07ebc416` |
| `updateApiKey` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b8f5e55b8b5a` |
| `updateConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `027a32858b10` |
| `updateConnector` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `403277f46120` |
| `updateConnectorPolicy` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `59407c26bbfe` |
| `updateDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e39ae6b629ea` |
| `updateDomainContact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b07c28c7fce5` |
| `updateDomainDnsMode` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2f848aa419fd` |
| `updateDomainDnsRecord` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `45f1f9b829e6` |
| `updateDomainNameservers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `49da5adeb7a9` |
| `updateDomainRegistration` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9e09647d6ca2` |
| `updateFeedback` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d2f01c70b6fa` |
| `updateMySettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `bfa81a63da51` |
| `updateNamedTeamDesignSystem` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7fb4a56c87db` |
| `updateNotifications` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1ef4ef3bbade` |
| `updateOAuthApp` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2f2093105895` |
| `updateSpace` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1ee5ff93fcb8` |
| `updateSpaceChannel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d82aa2772cde` |
| `updateSpaceComment` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bc7498089c55` |
| `updateSpaceCommentReaction` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `df1645499d0e` |
| `updateSpaceCommentReply` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0ffcd9ad4726` |
| `updateSpaceDatabaseRows` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `60c1a68e4338` |
| `updateSpaceKnowledgeBinding` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `904c7194d357` |
| `updateSpacePublicIdentity` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0630216bc1a4` |
| `updateSpaceShare` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `987a7e171c5b` |
| `updateSpaceShareEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `dd6a59df33e3` |
| `updateSpaceSourceConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3e4db04d1869` |
| `updateSpaceTagInheritance` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b4f42d8c8283` |
| `updateSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `109bc2ea87c9` |
| `updateSpaceTelemetry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9e3fb7f66a96` |
| `updateSubTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3ca35b667ef4` |
| `updateTeam` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `38516cc2a39d` |
| `updateTeamBillingSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3d09d6bcaa38` |
| `updateTeamDesignSystem` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c60bb59c3c05` |
| `updateTeamIdentityConnection` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1f2ba039085a` |
| `updateTeamLabel` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `eb1aef62f401` |
| `updateTeamMemberRole` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b15f6ddc502d` |
| `updateTeamMemory` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `435c35bfa579` |
| `updateTeamOAuthClient` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b34741414700` |
| `updateTeamSettings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d239721294aa` |
| `updateTeamSkill` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cb6b3813ffb8` |
| `updateTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `850d85f0b33a` |
| `updateWebhook` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bbcec980e8aa` |
| `update_plugin_settings` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `99660486c472` |
| `uploadSpaceBuildSourceArchive` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `820d51932403` |
| `uploadTeamDesignSystemAsset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `c75120af6719` |
| `validateSpaceTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `df4a8b545372` |
| `validateSpaceTrafficRules` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `40536d018aee` |
| `validateTeamTagRevision` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f71cd55cb2f5` |
| `verifyDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `31ca2c986ac7` |
| `verifySpaceCustomDomain` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `191900bdb4d0` |
| `withdrawShowAndTellEntry` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `27c4edf9245d` |
| `writeSpaceSourceNote` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5806ee6c335d` |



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
| week 2026-50 | `0.10.0` → `0.13.0` | `approvePublicSpaceRequest` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveSpaceShareRequest` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveTeamAddition` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `archiveNotifications` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `checkConnectionHealth` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `checkSpaceShare` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createConnection` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createConnectorPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createPublicSpaceRequest` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceDesktopApp` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceDesktopDownloads` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceMobileApp` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceMobileBundle` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceShareEntry` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceShareRequest` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamOAuthClient` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteConnector` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteConnectorPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteTeamOAuthClient` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `denyPublicSpaceRequest` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `denySpaceShareRequest` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `detectConnectorSource` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `disconnectConnection` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `endSpaceShareSessions` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getApprovalPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getConnection` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getConnector` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getConnectorCatalog` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getConnectorCredentialGuidance` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getConnectorRun` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainDnsRelease` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getEmailPreferences` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getEnterpriseEffectivePolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getMySpaceAccess` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceAdditions` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceApprovalPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpacePublicIdentity` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceShare` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceShareEntry` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceStats` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamAdditions` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamApprovalPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamOAuthClient` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listConnections` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listConnectorPolicies` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listConnectorRuns` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listConnectors` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainDnsHostZones` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainDnsReleases` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listNotifications` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listPublicSpaceRequests` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceApprovalRules` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceCommentFacets` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpacePublicSpaceRequests` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceShareEntries` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceShareRequests` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamApprovalRules` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamExternalAccessTeamConnectors` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamOAuthClients` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `markNotificationsRead` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `reconnectConnection` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshConnection` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `registerConnector` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `removeSpaceShareEntry` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `renameSpaceVariable` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `renameTeamVariable` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceSpaceVariables` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resendSpaceShareInvitation` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveConnectorPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `retryDomainDnsRelease` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rollbackDomainDnsRelease` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rotateSpaceShareSecret` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rotateTeamOAuthClientSecret` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceAddition` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setTeamAddition` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_apps` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `simulateApprovalPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateConnection` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateConnector` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateConnectorPolicy` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateEmailPreferences` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateFeedback` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updatePreferences` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updatePrivacySettings` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceCommentReply` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpacePublicIdentity` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceShare` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceShareEntry` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamOAuthClient` | tool_added |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveSpaceAccessRequest` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `checkSpaceGrantAccess` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `completeSpaceUserDeletion` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainProviderConnection` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceAccess` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceCommentsEmbedTicket` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceGrant` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceRealtimeToken` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersionVisualReview` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `create_visual_review` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `denySpaceAccessRequest` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `disconnectDomainConnectLink` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceCollaboration` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceCommentsEmbedConfig` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTelemetry` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceUser` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceUsersSettings` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceWorkMode` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getVisualReview` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `inviteSpacePerson` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainConnectLinks` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainProviderConnectionZones` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainProviderConnections` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceAccess` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceAccessRequests` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceDataSources` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceGrants` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpacePeople` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceUserSessions` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceUsers` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `logoutAllSpaceSessions` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `preflightSpaceBuild` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `removeSpacePerson` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceSpaceGrant` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceSpacePersonRoles` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resendSpacePersonInvitation` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeDomainProviderConnection` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeSpaceAccess` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeSpaceGrant` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeSpaceUserSessions` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceUserSuspended` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceWorkMode` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitEvents` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitVisualReview` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `submit_visual_review` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateFeedbackContact` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceAccess` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceCollaboration` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceUsersSettings` | tool_removed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `abandonSpaceTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `abandonSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `abandonTeamTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `abandonTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `acceptSpaceTransfer` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `acceptSpaceTransfer` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `acceptTeamInvitation` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `acceptTeamInvitation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `acknowledgeSpaceContentSync` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `acknowledgeSpaceContentSync` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSpaceCustomDomain` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSpaceCustomDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSpaceLabel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSpaceRequesterToSubteam` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSpaceRequesterToSubteam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSubTeamMember` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `addSubTeamMember` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `analyzeSpaceSourceConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `appendUploadChunk` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `appendUploadChunk` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `applyDomainDnsRecordBatch` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `applyDomainDnsRecordBatch` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `applySpaceRuntimeChanges` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `applySpaceRuntimeChanges` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `applySpaceTagConfig` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `applySpaceTagConfig` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `applyTeamTagConfig` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `applyTeamTagConfig` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveConnectorServingRequest` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveConnectorServingRequest` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveSpaceTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveTeamTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `approveTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `archiveSpace` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `archiveSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `askDocs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `attachDomainDnsProviderZone` | description_changed | length 156 -&gt; 288 |
| week 2026-50 | `0.10.0` → `0.13.0` | `attachDomainDnsProviderZone` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `attachDomainDnsProviderZone` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `bindSpaceConnector` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `blockSpaceCommenter` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `cancelBuild` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `cancelBuild` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `cancelSpaceTransfer` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `cancelTeamPurchase` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `cancelTeamPurchase` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `cancelUpload` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `checkDomainAvailabilityBatch` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `choose_space` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `clearUsageBudget` | description_changed | length 98 -&gt; 436 |
| week 2026-50 | `0.10.0` → `0.13.0` | `clearUsageBudget` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `cli_login` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `closeSpaceSourceWorkspace` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `closeSpaceSourceWorkspace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `commitSpaceSourceWorkspaceChanges` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `commitSpaceSourceWorkspaceChanges` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `compareSpaceDeploymentVersions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `compare_space_deployment_versions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `compare_space_source_versions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `completeUpload` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `completeUpload` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `computeSpaceRouting` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `confirmTeamPurchase` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `confirmTeamPurchase` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `convertSpaceContentSource` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `convertSpaceContentSource` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `countPendingInvitations` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createAbuseReport` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createAbuseReport` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createApiKey` | description_changed | length 394 -&gt; 681 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createApiKey` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createApiKey` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDashboardLink` | description_changed | length 863 -&gt; 904 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDashboardLink` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDashboardLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomain` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainContact` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainContact` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainDnsRecord` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainDnsRecord` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainRegistrationAction` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createDomainRegistrationAction` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createFeedback` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createFeedback` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createOAuthApp` | description_changed | length 262 -&gt; 415 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createOAuthApp` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createOAuthApp` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createPublish` | description_changed | length 1310 -&gt; 1354 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createPublish` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createPublish` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createPushRemote` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createPushRemote` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpace` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'X-Spacefast-Idempotency-Principal' added (optional); property 'contentType' removed; property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceBuild` | description_changed | length 532 -&gt; 199 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceBuild` | input_schema_changed (schema_other) | property 'body': type changed |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceBuild` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceCommentReply` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceCommentReply` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceContentAdminLink` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceContentAdminLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceDatabaseRows` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceDatabaseRows` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceOpenLink` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceOpenLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceRestApiToken` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceRestApiToken` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceBranch` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceBranch` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceCommit` | description_changed | length 670 -&gt; 829 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceCommit` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceCommit` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceCommitFromDiff` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceCommitFromDiff` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceConnection` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceEphemeralBranch` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceEphemeralBranch` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceEphemeralRemote` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceEphemeralRemote` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceImportRemote` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceImportRemote` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourcePushRemote` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourcePushRemote` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceTag` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceTag` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceWorkspace` | description_changed | length 970 -&gt; 1299 |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceWorkspace` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceSourceWorkspace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceStorageObject` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceStorageObject` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTagDebugSession` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTagDebugSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTagPreviewSession` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTagPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTransfer` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceTransfer` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersion` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersion` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersionComment` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersionComment` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersionPreviewSession` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSpaceVersionPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSubTeam` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createSubTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeam` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamActivityExport` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamActivityExport` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamAutoEnrollEntry` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamAutoEnrollEntry` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamIdentityConnection` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamIdentityConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamInvitation` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamInvitation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamLabel` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamLabel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamMembershipRequest` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamMembershipRequest` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamMemory` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamMemory` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamTagPreviewSession` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamTagPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createUpload` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createUpload` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `createWebhook` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `createWebhook` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `decide_execution_approval` | input_schema_changed (schema_other) | property 'alsoDecide' added (optional); property 'alwaysAllowTool' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `decide_execution_approval` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `decide_execution_approval` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `declineTeamInvitation` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `declineTeamInvitation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteDomainDnsRecord` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteOAuthApp` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceComment` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceCommentReply` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceCustomDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceDatabaseRows` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceSourceBranch` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceSourceConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceSourceEphemeralBranch` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceSourceNote` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceSourceNote` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceSourceTag` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceStorageObject` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceVariable` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSpaceVersion` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteSubTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteTeamAutoEnrollEntry` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteTeamLabel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteTeamMemory` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteTeamVariable` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `deleteWebhook` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `denyConnectorServingRequest` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `denyConnectorServingRequest` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `diffSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `diffTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `downloadSpaceSourceArchive` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `editSpaceSourceWorkspaceFiles` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `editSpaceSourceWorkspaceFiles` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `enrollTeamLabs` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `enrollTeamLabs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `ensureTeamContext` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `ensureTeamContext` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `execute` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `exportDomainDnsZone` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `exportSpaceComments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `exportSpaceVersionComments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `finalizeSpaceVersion` | input_schema_changed (schema_narrowed) | property 'contentType' removed |
| week 2026-50 | `0.10.0` → `0.13.0` | `finalizeSpaceVersion` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getAccount` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getApiKey` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getBuild` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getBuildReceipt` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getConnectorServingRequest` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getContext` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDocsPage` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainAvailability` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainDiagnostics` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainDnsCapabilities` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainDnsOperation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainNameservers` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainProduct` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainRegistration` | description_changed | length 558 -&gt; 631 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainRegistration` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getDomainWhois` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getFeedback` | description_changed | length 93 -&gt; 86 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getFeedback` | input_schema_changed (schema_narrowed) | property 'feedbackId' added (required); property 'ref' removed |
| week 2026-50 | `0.10.0` → `0.13.0` | `getFeedback` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getJoinLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getMe` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getOAuthApp` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getOperation` | description_changed | length 137 -&gt; 189 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getOperation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getPlanCode` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getPluginSettings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getPricing` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSlugAvailability` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceAnalytics` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceAnalyticsProfile` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceApplyState` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceClient` | input_schema_changed (schema_other) | schema changed |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceClient` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceComment` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceCommentsLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceContentMedia` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceContentSourceConflict` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceContentSyncStatus` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceCustomDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceCustomDomainConnectSetup` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceCustomDomainDiagnostics` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDatabase` | description_changed | length 347 -&gt; 346 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDatabase` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDatabaseDump` | description_changed | length 318 -&gt; 359 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDatabaseDump` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDatabaseExport` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDatabaseExportPage` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceDiagnostics` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceEffectiveTag` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceEffectiveTags` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceEmail` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpacePlanPolicy` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceRuntime` | description_changed | length 103 -&gt; 240 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceRuntime` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceAvailability` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceBlame` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceCommit` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceCommitDiff` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceDiff` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceFile` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceNote` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceWebhookDelivery` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceWorkspaceConflicts` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceWorkspaceDiff` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSourceWorkspaceStatus` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceSubjects` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTagConsentPolicy` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTagInheritance` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTagPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTagRelease` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTagRevisionGraph` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTags` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceTransfer` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersion` | description_changed | length 84 -&gt; 185 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersion` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersionConventionArtifactContent` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersionRoutingSummary` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersionVisualScreenshot` | description_changed | length 130 -&gt; 209 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersionVisualScreenshot` | input_schema_changed (schema_widened) | property 'overlays' added (optional); property 'theme' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVersionVisualScreenshot` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVisualPreview` | description_changed | length 143 -&gt; 208 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceVisualPreview` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getSpaceZeroContentModel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamAccessDefaults` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamActivityExport` | description_changed | length 321 -&gt; 643 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamActivityExport` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamAgentContext` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamBilling` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamDesignSystem` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamDesignSystemAsset` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamEntitlements` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamExternalAccessSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamExternalAccessSummary` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamInvitation` | description_changed | length 111 -&gt; 136 |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamInvitation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamJoinLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamMemberOffboarding` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamMemberSignIn` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamMembershipRequest` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamPlanPolicy` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamPurchase` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamSettings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamSubteamUsage` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamTagPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamTagRelease` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTeamTagRevisionGraph` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getTrafficRuleCatalog` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getUpload` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getUsage` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getWebhook` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `getWebhookDelivery` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `importUploadFile` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'file' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `importUploadFile` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `leaveTeamLabs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listActivity` | input_schema_changed (schema_widened) | property 'personId' added (optional); property 'setting' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listActivity` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listAgents` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listApiKeys` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listAuthMethods` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listBuildEvents` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listBuildLogs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listConnectorServingRequests` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDocs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainConnectAuthorizations` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainConnectTemplates` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainContacts` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainDnsOperations` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainDnsRecords` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainIdeas` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainProducts` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomainSuggestions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listDomains` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listFeedback` | input_schema_changed (schema_other) | property 'cursor' added (optional); property 'limit' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listFeedback` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listManagedDomains` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listMyShowAndTellSubmissions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listMyTeamMembershipRequests` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listOAuthApps` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listOperations` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listShowAndTellEntries` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listShowAndTellSubmissions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceAccessLogs` | input_schema_changed (schema_widened) | property 'hostname' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceAccessLogs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceActivity` | input_schema_changed (schema_widened) | property 'personId' added (optional); property 'setting' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceActivity` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceBuilds` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceChannelHistory` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceChannels` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceCommentMentionable` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceComments` | input_schema_changed (schema_other) | property 'author' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceComments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceConnectorBindings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceCreationDestinations` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceCrons` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceDatabaseRows` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceDatabaseTables` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceDomains` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceEdgeLogs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceFiles` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceLogs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceRuntimeLogs` | input_schema_changed (schema_widened) | property 'includeSource' added (optional); property 'source' added (optional); property 'versionId' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceRuntimeLogs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceRuntimeRealtimeEvents` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceBranches` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceCommits` | input_schema_changed (schema_other) | property 'connectionType' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceCommits` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceFiles` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceNotesRefs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceTags` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceWebhookDeliveries` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceSourceWorkspaces` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceStorageObjects` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTagActivity` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTagPreviewSessions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTagReleases` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTagRevisions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTagTemplates` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTrafficRules` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTransfers` | description_changed | length 267 -&gt; 362 |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTransfers` | input_schema_changed (schema_other) | property 'direction' added (optional); property 'team' no longer required; property 'team' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceTransfers` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVariables` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionComments` | input_schema_changed (schema_other) | property 'author' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionComments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionConventionArtifacts` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionFileLinks` | description_changed | length 416 -&gt; 689 |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionFileLinks` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionFiles` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersionLogs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceVersions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaceZeroAbilities` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaces` | input_schema_changed (schema_widened) | property 'ids' added (optional); property 'includePendingInvitations' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSpaces` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSubTeamMembers` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listSubTeams` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTagTemplates` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamActivity` | input_schema_changed (schema_widened) | property 'personId' added (optional); property 'setting' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamActivity` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamAutoEnrollEntries` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamCredits` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamExternalAccess` | input_schema_changed (schema_widened) | property 'access': enum values added |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamExternalAccess` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamExternalAccessPeople` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamExternalAccessTeams` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamIdentityConnections` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamInactiveSpaces` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamInvitations` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamLabels` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamLabs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamMemberSignInBlocked` | description_changed | length 311 -&gt; 419 |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamMemberSignInBlocked` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamMembers` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamMembershipRequests` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamMemories` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamSkills` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamSpaceAccessRequests` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamSpaces` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamTagActivity` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamTagPreviewSessions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamTagReleases` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamTagRevisions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamTagTemplates` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeamVariables` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listTeams` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listUsageBudgets` | description_changed | length 171 -&gt; 315 |
| week 2026-50 | `0.10.0` → `0.13.0` | `listUsageBudgets` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listVisitorConnectionUsers` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listWebhookDeliveries` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `listWebhooks` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `lockDownTeamExternalAccess` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `lockDownTeamExternalAccess` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `markSpaceCommentRead` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `markSpaceCommentRead` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `mergeSpaceSourceBranches` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `mergeSpaceSourceBranches` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `migrateSpaceDatabase` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `migrateSpaceDatabase` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `moderateShowAndTellEntry` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `moderateShowAndTellEntry` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `moveSpaceSubjects` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `moveSpaceSubjects` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `open_space_file` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `open_spacefast` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `operation_status` | description_changed | length 560 -&gt; 566 |
| week 2026-50 | `0.10.0` → `0.13.0` | `operation_status` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `operation_status` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `patchSpaceCustomDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `patchSpaceTagRevisionGraph` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `patchTeamTagRevisionGraph` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `pauseSpaceTrafficRules` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `pauseSpaceTrafficRules` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `preflightDomain` | description_changed | length 263 -&gt; 354 |
| week 2026-50 | `0.10.0` → `0.13.0` | `preflightDomain` | input_schema_changed (schema_widened) | property 'include' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `preflightDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `prepareSpaceSourceWorkspaceUndo` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `prepareSpaceSourceWorkspaceUndo` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `promoteSpaceVersion` | description_changed | length 478 -&gt; 528 |
| week 2026-50 | `0.10.0` → `0.13.0` | `promoteSpaceVersion` | input_schema_changed (schema_other) | property 'contentType' removed; property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `promoteSpaceVersion` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `publish` | description_changed | length 2338 -&gt; 3075 |
| week 2026-50 | `0.10.0` → `0.13.0` | `publish` | input_schema_changed (schema_widened) | property 'access': enum values added |
| week 2026-50 | `0.10.0` → `0.13.0` | `publish` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `publish` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `purchaseDomain` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `purchaseDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rankDomainCandidates` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `readSpaceComments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `readSpaceStorageObject` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_domain_app` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_execution_approval` | input_schema_changed (schema_widened) | property 'waitMs' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_execution_approval` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_execution_approval` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_plugin_settings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_space_app` | input_schema_changed (schema_other) | property 'request' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_space_app` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_space_app` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `read_space_library` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `reconcileSpaceContentSync` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `reconcileSpaceContentSync` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `redeemTeamCredit` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `redeemTeamCredit` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `redeliverWebhookDelivery` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `redeliverWebhookDelivery` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshBuildSourceUpload` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshBuildSourceUpload` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshDomainDnsSnapshot` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshDomainDnsSnapshot` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshSpaceVersionUpload` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `refreshSpaceVersionUpload` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `releaseSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `releaseTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `removeDomainConnectTemplate` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `removeSpaceLabel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `removeSubTeamMember` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `removeTeamMember` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceSpaceCustomDomainDnsRecords` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceSpaceCustomDomainDnsRecords` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceSpaceTagRevisionGraph` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `replaceTeamTagRevisionGraph` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `requestApproval` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `requestApproval` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `requestSpaceConnectorServing` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `requestSpaceConnectorServing` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resendTeamInvitation` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resendTeamInvitation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resetTeamJoinLink` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resetTeamJoinLink` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveResource` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveSpaceContentSourceConflict` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveSpaceContentSourceConflict` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveSpaceSourceWorkspaceConflicts` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveSpaceSourceWorkspaceConflicts` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveSpaceSubject` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveTeamMembershipRequest` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resolveTeamMembershipRequest` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `restoreSpace` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `restoreSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `restoreSpaceSourceWorkspaceFiles` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `restoreSpaceSourceWorkspaceFiles` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resumeAction` | description_changed | length 251 -&gt; 279 |
| week 2026-50 | `0.10.0` → `0.13.0` | `resumeAction` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'waitMs' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resumeAction` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resumeSpaceTrafficRules` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `resumeSpaceTrafficRules` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resume_execution` | description_changed | length 555 -&gt; 675 |
| week 2026-50 | `0.10.0` → `0.13.0` | `resume_execution` | input_schema_changed (schema_widened) | property 'action': enum values added |
| week 2026-50 | `0.10.0` → `0.13.0` | `resume_execution` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `resume_execution` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `retryBuild` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `retryBuild` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `retryDomainSsl` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `retryDomainSsl` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `retrySpaceCustomDomainSsl` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `retrySpaceCustomDomainSsl` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeApiKey` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeDomainConnectAuthorization` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeSpaceTagPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeTeamIdentityConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeTeamInvitation` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeTeamTagPreviewSession` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `revokeVisitorConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rollbackSpaceTagRelease` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `rollbackSpaceTagRelease` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rollbackTeamTagRelease` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `rollbackTeamTagRelease` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rotateOAuthAppSecret` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `rotateOAuthAppSecret` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `rotateWebhook` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `rotateWebhook` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `runSpaceCron` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `runSpaceCron` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `search` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `searchDocs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `searchDomains` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `searchSpaceSourceFiles` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `search_connector_tools` | description_changed | length 1167 -&gt; 1256 |
| week 2026-50 | `0.10.0` → `0.13.0` | `search_connector_tools` | input_schema_changed (schema_other) | property 'action': enum values added; property 'executionId': format added |
| week 2026-50 | `0.10.0` → `0.13.0` | `search_connector_tools` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `search_connector_tools` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `search_space_mentions` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceConnectorPublicServing` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceSourceAvailability` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceVariable` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `setSpaceVariable` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setTeamAccessDefaults` | description_changed | length 1689 -&gt; 1826 |
| week 2026-50 | `0.10.0` → `0.13.0` | `setTeamAccessDefaults` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `setTeamAccessDefaults` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setTeamVariable` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `setTeamVariable` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setUsageBudget` | description_changed | length 500 -&gt; 928 |
| week 2026-50 | `0.10.0` → `0.13.0` | `setUsageBudget` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `setUsageBudget` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `setupSpaceEmail` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `setupSpaceEmail` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_domains` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_analytics` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_build_logs` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_comments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_database` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_deployments` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_domains` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_preview` | description_changed | length 185 -&gt; 266 |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_preview` | output_schema_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_preview` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_share` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_source_changes` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_source_files` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `show_space_source_history` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `sign_in` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `stageSpaceSourceWorkspaceChanges` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `stageSpaceSourceWorkspaceChanges` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitShowAndTellEntry` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitSpaceTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitTeamTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `submitTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `syncSpaceSource` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `syncSpaceSource` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `syncSpaceSourceWorkspace` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `syncSpaceSourceWorkspace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `unbindSpaceConnector` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `unblockSpaceCommenter` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `undoTeamDesignSystemChange` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `undoTeamDesignSystemChange` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `unstageSpaceSourceWorkspaceChanges` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `unstageSpaceSourceWorkspaceChanges` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateApiKey` | description_changed | length 146 -&gt; 248 |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateApiKey` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateApiKey` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainContact` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainContact` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainDnsMode` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainDnsMode` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainDnsRecord` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainNameservers` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateDomainRegistration` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateOAuthApp` | description_changed | length 139 -&gt; 258 |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateOAuthApp` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateOAuthApp` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updatePluginSettings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpace` | input_schema_changed (schema_other) | property 'If-Match' added (optional); property 'X-Spacefast-Continuation-Token' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpace` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceChannel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceComment` | description_changed | length 211 -&gt; 282 |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceComment` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceComment` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceCommentReaction` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceCommentReaction` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceDatabaseRows` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceSourceConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceTagInheritance` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceTelemetry` | description_changed | length 244 -&gt; 256 |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceTelemetry` | input_schema_changed (schema_other) | property 'body' no longer required; property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSpaceTelemetry` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateSubTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeam` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamDesignSystem` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamDesignSystem` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamIdentityConnection` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamLabel` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamMemberRole` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamMemory` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamSettings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamSkill` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `updateWebhook` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `update_plugin_settings` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `uploadSpaceBuildSourceArchive` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `uploadTeamDesignSystemAsset` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `uploadTeamDesignSystemAsset` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `validateSpaceTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `validateSpaceTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `validateSpaceTrafficRules` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `validateTeamTagRevision` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `validateTeamTagRevision` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `verifyDomain` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `verifyDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `verifySpaceCustomDomain` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `verifySpaceCustomDomain` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `withdrawShowAndTellEntry` | input_schema_changed (schema_widened) | property 'Idempotency-Key' added (optional) |
| week 2026-50 | `0.10.0` → `0.13.0` | `withdrawShowAndTellEntry` | annotations_changed |  |
| week 2026-50 | `0.10.0` → `0.13.0` | `writeSpaceSourceNote` | input_schema_changed (schema_other) | property 'Idempotency-Key' added (optional); property 'body' changed (annotations/descriptions) |
| week 2026-50 | `0.10.0` → `0.13.0` | `writeSpaceSourceNote` | annotations_changed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getMySettings` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getNamedTeamDesignSystem` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getSpaceContext` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getSpaceKnowledgeBinding` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getSpaceStatsReport` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getSpaceVersionSource` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getTeamDesignSystemMarkdown` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `listMySettingsRevisions` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `listMyTeamInvitations` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `listSpaceContextMemories` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `listTeamDesignSystems` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `searchKnowledge` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `show_space_stats` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `undoNamedTeamDesignSystemChange` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateMySettings` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateNamedTeamDesignSystem` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateNotifications` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateSpaceKnowledgeBinding` | tool_added |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `archiveNotifications` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `countPendingInvitations` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `createTeamIdentityConnection` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getEmailPreferences` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `getPluginSettings` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `markNotificationsRead` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateEmailPreferences` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updatePluginSettings` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updatePreferences` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `updatePrivacySettings` | tool_removed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `createApiKey` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `createFeedback` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `createSpaceOpenLink` | description_changed | length 298 -&gt; 468 |
| week 2026-51 | `0.13.0` → `0.17.0` | `createTeamActivityExport` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `createTeamOAuthClient` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `deleteTeamMemory` | description_changed | length 274 -&gt; 522 |
| week 2026-51 | `0.13.0` → `0.17.0` | `getApprovalPolicy` | input_schema_changed (schema_widened) | property 'category': enum values added |
| week 2026-51 | `0.13.0` → `0.17.0` | `getSpaceDatabase` | description_changed | length 346 -&gt; 397 |
| week 2026-51 | `0.13.0` → `0.17.0` | `getSpaceDatabaseDump` | description_changed | length 359 -&gt; 390 |
| week 2026-51 | `0.13.0` → `0.17.0` | `getTeamAgentContext` | description_changed | length 1580 -&gt; 1670 |
| week 2026-51 | `0.13.0` → `0.17.0` | `getTeamDesignSystemAsset` | description_changed | length 330 -&gt; 445 |
| week 2026-51 | `0.13.0` → `0.17.0` | `getTeamDesignSystemAsset` | input_schema_changed (schema_widened) | property 'scope' added (optional) |
| week 2026-51 | `0.13.0` → `0.17.0` | `listActivity` | description_changed | length 316 -&gt; 536 |
| week 2026-51 | `0.13.0` → `0.17.0` | `listActivity` | input_schema_changed (schema_widened) | property 'approvalId' added (optional); property 'grantId' added (optional); property 'scope' added (optional) |
| week 2026-51 | `0.13.0` → `0.17.0` | `listNotifications` | description_changed | length 84 -&gt; 191 |
| week 2026-51 | `0.13.0` → `0.17.0` | `listNotifications` | input_schema_changed (schema_widened) | property 'spaceId' added (optional); property 'state' added (optional); property 'teamId' added (optional) |
| week 2026-51 | `0.13.0` → `0.17.0` | `listSpaceActivity` | input_schema_changed (schema_widened) | property 'approvalId' added (optional); property 'grantId' added (optional); property 'scope' added (optional) |
| week 2026-51 | `0.13.0` → `0.17.0` | `listTeamActivity` | input_schema_changed (schema_widened) | property 'approvalId' added (optional); property 'grantId' added (optional); property 'scope' added (optional) |
| week 2026-51 | `0.13.0` → `0.17.0` | `listTeamMemories` | description_changed | length 444 -&gt; 555 |
| week 2026-51 | `0.13.0` → `0.17.0` | `open_spacefast` | other_changed | title or other top-level field changed |
| week 2026-51 | `0.13.0` → `0.17.0` | `publish` | description_changed | length 3075 -&gt; 3086 |
| week 2026-51 | `0.13.0` → `0.17.0` | `read_space_app` | input_schema_changed (schema_other) | property 'request' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `read_space_app` | output_schema_changed |  |
| week 2026-51 | `0.13.0` → `0.17.0` | `read_space_library` | other_changed | title or other top-level field changed |
| week 2026-51 | `0.13.0` → `0.17.0` | `requestApproval` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `show_space_analytics` | description_changed | length 136 -&gt; 150 |
| week 2026-51 | `0.13.0` → `0.17.0` | `show_space_share` | other_changed | title or other top-level field changed |
| week 2026-51 | `0.13.0` → `0.17.0` | `simulateApprovalPolicy` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateApiKey` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateTeam` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateTeamDesignSystem` | description_changed | length 1212 -&gt; 1210 |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateTeamDesignSystem` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-51 | `0.13.0` → `0.17.0` | `updateTeamOAuthClient` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `addTeamSpaceBoost` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `cancelTeamSpaceBoost` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `describeSpaceEditing` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `getApprovalStatus` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `getTeamBillingSettings` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `getTeamBillingWallet` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `getTeamSpaceBoost` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `readSpaceSourceFiles` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_secrets` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateTeamBillingSettings` | tool_added |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `addSpaceCustomDomain` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `appendUploadChunk` | description_changed | length 196 -&gt; 241 |
| week 2026-52 | `0.17.0` → `0.19.0` | `appendUploadChunk` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `applySpaceTagConfig` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `attachDomainDnsProviderZone` | description_changed | length 288 -&gt; 187 |
| week 2026-52 | `0.17.0` → `0.19.0` | `choose_space` | input_schema_changed (schema_other) | property 'query' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `choose_space` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `commitSpaceSourceWorkspaceChanges` | description_changed | length 138 -&gt; 334 |
| week 2026-52 | `0.17.0` → `0.19.0` | `commitSpaceSourceWorkspaceChanges` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `compare_space_deployment_versions` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `compare_space_source_versions` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `createFeedback` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `createPublish` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `createSpace` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `createSpaceShareEntry` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `createUpload` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `editSpaceSourceWorkspaceFiles` | description_changed | length 113 -&gt; 342 |
| week 2026-52 | `0.17.0` → `0.19.0` | `editSpaceSourceWorkspaceFiles` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `finalizeSpaceVersion` | input_schema_changed (schema_widened) | property 'expand' added (optional) |
| week 2026-52 | `0.17.0` → `0.19.0` | `getContext` | description_changed | length 510 -&gt; 702 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getDocsPage` | description_changed | length 170 -&gt; 234 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getDomainDiagnostics` | description_changed | length 84 -&gt; 233 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getPlanCode` | description_changed | length 248 -&gt; 246 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getSpaceCustomDomainDiagnostics` | description_changed | length 64 -&gt; 228 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getSpaceDatabaseExport` | description_changed | length 161 -&gt; 150 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getSpaceDatabaseExportPage` | description_changed | length 165 -&gt; 333 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getSpaceShare` | input_schema_changed (schema_widened) | property 'controls' added (optional); property 'expand' added (optional) |
| week 2026-52 | `0.17.0` → `0.19.0` | `getSpaceStatsReport` | description_changed | length 223 -&gt; 383 |
| week 2026-52 | `0.17.0` → `0.19.0` | `getUsage` | description_changed | length 369 -&gt; 373 |
| week 2026-52 | `0.17.0` → `0.19.0` | `importUploadFile` | input_schema_changed (schema_other) | property 'receipt' added (optional); property 'file' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `listDomainDnsHostZones` | description_changed | length 171 -&gt; 156 |
| week 2026-52 | `0.17.0` → `0.19.0` | `listSpaceDatabaseRows` | description_changed | length 401 -&gt; 514 |
| week 2026-52 | `0.17.0` → `0.19.0` | `listSpaceDatabaseRows` | input_schema_changed (schema_other) | property 'columns' added (optional); property 'groupBy' added (optional); property 'summary' added (optional); property 'limit': maximum changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `listSpaceTrafficRules` | description_changed | length 386 -&gt; 450 |
| week 2026-52 | `0.17.0` → `0.19.0` | `listSpaces` | input_schema_changed (schema_other) | property 'query' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `listTeamCredits` | description_changed | length 258 -&gt; 271 |
| week 2026-52 | `0.17.0` → `0.19.0` | `listUsageBudgets` | description_changed | length 315 -&gt; 427 |
| week 2026-52 | `0.17.0` → `0.19.0` | `open_space_file` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `open_spacefast` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `operation_status` | description_changed | length 566 -&gt; 540 |
| week 2026-52 | `0.17.0` → `0.19.0` | `operation_status` | input_schema_changed (schema_widened) | property 'includeActivation' added (optional) |
| week 2026-52 | `0.17.0` → `0.19.0` | `operation_status` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `patchSpaceCustomDomain` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `publish` | description_changed | length 3086 -&gt; 3150 |
| week 2026-52 | `0.17.0` → `0.19.0` | `publish` | input_schema_changed (schema_other) | property 'path' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `publish` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `read_execution_approval` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `read_space_app` | input_schema_changed (schema_other) | property 'request' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `read_space_app` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `read_space_library` | input_schema_changed (schema_other) | schema changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `read_space_library` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `replaceSpaceTagRevisionGraph` | input_schema_changed (schema_narrowed) | property 'If-Match' added (required) |
| week 2026-52 | `0.17.0` → `0.19.0` | `replaceSpaceVariables` | description_changed | length 185 -&gt; 401 |
| week 2026-52 | `0.17.0` → `0.19.0` | `replaceSpaceVariables` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `replaceTeamTagRevisionGraph` | input_schema_changed (schema_narrowed) | property 'If-Match' added (required) |
| week 2026-52 | `0.17.0` → `0.19.0` | `requestApproval` | description_changed | length 634 -&gt; 710 |
| week 2026-52 | `0.17.0` → `0.19.0` | `runSpaceCron` | description_changed | length 573 -&gt; 416 |
| week 2026-52 | `0.17.0` → `0.19.0` | `searchDocs` | description_changed | length 420 -&gt; 484 |
| week 2026-52 | `0.17.0` → `0.19.0` | `search_connector_tools` | description_changed | length 1256 -&gt; 1316 |
| week 2026-52 | `0.17.0` → `0.19.0` | `search_connector_tools` | input_schema_changed (schema_other) | property 'addresses' added (optional); property 'calls' added (optional); property 'cursor' added (optional); property 'includeSchema' added (optional); property 'revision' added (optional); property 'action': enum values added; property 'address': maxLength added; property 'connector': maxLength added; property 'limit' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `search_connector_tools` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `setSpaceVariable` | description_changed | length 336 -&gt; 509 |
| week 2026-52 | `0.17.0` → `0.19.0` | `setSpaceVariable` | input_schema_changed (schema_other) | property 'body': type changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `setTeamVariable` | description_changed | length 136 -&gt; 309 |
| week 2026-52 | `0.17.0` → `0.19.0` | `setTeamVariable` | input_schema_changed (schema_other) | property 'body': type changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `setUsageBudget` | description_changed | length 928 -&gt; 1689 |
| week 2026-52 | `0.17.0` → `0.19.0` | `setUsageBudget` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_domains` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_analytics` | description_changed | length 150 -&gt; 183 |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_analytics` | input_schema_changed (schema_other) | property 'window' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_analytics` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_analytics` | annotations_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_apps` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_build_logs` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_comments` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_database` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_deployments` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_domains` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_preview` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_share` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_source_changes` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_source_files` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_source_history` | other_changed | title or other top-level field changed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_stats` | description_changed | length 206 -&gt; 250 |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_stats` | input_schema_changed (schema_narrowed) | property 'window': enum values removed |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_stats` | output_schema_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `show_space_stats` | annotations_changed |  |
| week 2026-52 | `0.17.0` → `0.19.0` | `sign_in` | description_changed | length 341 -&gt; 420 |
| week 2026-52 | `0.17.0` → `0.19.0` | `sign_in` | input_schema_changed (schema_widened) | property 'temporaryAccount' added (optional) |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateDomain` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateFeedback` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateSpace` | description_changed | length 152 -&gt; 266 |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateSpace` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateSpaceShare` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-52 | `0.17.0` → `0.19.0` | `updateSpaceTelemetry` | description_changed | length 256 -&gt; 241 |
| week 2026-52 | `0.17.0` → `0.19.0` | `validateSpaceTrafficRules` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |


