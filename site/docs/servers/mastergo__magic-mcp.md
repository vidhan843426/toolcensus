# `@mastergo/magic-mcp`

| | |
|---|---|
| Latest observed version | `0.2.26` |
| Status | ok |
| Weekly downloads | 17483 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:ccd5f0bcbbc516a5` |

!!! tip "Improvement hints"
    - Consider publishing from CI with npm provenance (`npm publish --provenance`).
    - Consider listing the server in the official MCP Registry.
    - Consider adding tool annotations (`readOnlyHint`, `destructiveHint`, ...) to 15 of 15 tools.
    - Consider `additionalProperties: false` on the input schema of 14 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | False |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 8 |
| `releases_last_90d` | 17 |
| `median_days_between_releases` | 3.63 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (15)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `mcp__C2d` | — | yes | no | `753142992f02` |
| `mcp__applyDesign` | — | yes | no | `af7caad12cde` |
| `mcp__downloadExportAssets` | — | no | no | `300b79d7fa10` |
| `mcp__extractSvg` | — | no | no | `a726a3b887b9` |
| `mcp__getComponentGenerator` | — | yes | no | `76a47a8e121e` |
| `mcp__getComponentLink` | — | yes | no | `9ff6fb9a005d` |
| `mcp__getD2c` | — | yes | no | `db4c701a7b22` |
| `mcp__getDesignSections` | — | no | no | `0d62982bb3c9` |
| `mcp__getDsl` | — | no | no | `477cf35c6cd9` |
| `mcp__getExportList` | — | no | no | `80202715587b` |
| `mcp__getFlutterGenerator` | — | yes | no | `407cfad42660` |
| `mcp__getMeta` | — | yes | no | `05381ddce79d` |
| `mcp__getPageLayers` | — | no | no | `55eb080204ef` |
| `mcp__renderLayers` | — | no | no | `f2393166ee0d` |
| `version_0_2_26` | — | no | no | `95e42ec73828` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__downloadExportAssets` | tool_added |  |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getExportList` | tool_added |  |
| week 2026-47 | `0.2.15` → `0.2.18` | `version_0_2_18` | tool_added |  |
| week 2026-47 | `0.2.15` → `0.2.18` | `version_0_2_15` | tool_removed |  |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__C2d` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__applyDesign` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__extractSvg` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getComponentGenerator` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getComponentLink` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getD2c` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getDesignSections` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getDsl` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getFlutterGenerator` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getMeta` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-47 | `0.2.15` → `0.2.18` | `mcp__getPageLayers` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__renderLayers` | tool_added |  |
| week 2026-48 | `0.2.18` → `0.2.22` | `version_0_2_22` | tool_added |  |
| week 2026-48 | `0.2.18` → `0.2.22` | `version_0_2_18` | tool_removed |  |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__downloadExportAssets` | description_changed | length 2503 -&gt; 3084 |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__getDesignSections` | description_changed | length 4759 -&gt; 8074 |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__getDsl` | description_changed | length 699 -&gt; 3156 |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__getExportList` | description_changed | length 2772 -&gt; 3112 |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__getPageLayers` | description_changed | length 3347 -&gt; 3755 |
| week 2026-48 | `0.2.18` → `0.2.22` | `mcp__getPageLayers` | input_schema_changed (schema_other) | property 'layerId' changed (annotations/descriptions) |
| week 2026-49 | `0.2.22` → `0.2.24` | `version_0_2_24` | tool_added |  |
| week 2026-49 | `0.2.22` → `0.2.24` | `version_0_2_22` | tool_removed |  |
| week 2026-49 | `0.2.22` → `0.2.24` | `mcp__getComponentLink` | description_changed | length 310 -&gt; 457 |
| week 2026-50 | `0.2.24` → `0.2.26` | `version_0_2_26` | tool_added |  |
| week 2026-50 | `0.2.24` → `0.2.26` | `version_0_2_24` | tool_removed |  |


