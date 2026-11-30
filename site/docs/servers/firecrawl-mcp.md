# `firecrawl-mcp`

| | |
|---|---|
| Latest observed version | `3.42.0` |
| Status | ok |
| Weekly downloads | 95517 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.firecrawl/firecrawl-mcp-server |
| Surface hash | `sha256:1c645c8b90a3cb8a` |



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 39 |
| `median_days_between_releases` | 0.45 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (28)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `alexandria_library_read` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `55cd84661ee2` |
| `alexandria_library_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bfa7b3edfc80` |
| `firecrawl_agent` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `3303eb78d13a` |
| `firecrawl_agent_status` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `740b07de711b` |
| `firecrawl_check_crawl_status` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `09f0c78c5ade` |
| `firecrawl_crawl` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d0251a9acf7d` |
| `firecrawl_credit_usage` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `052e7047adb1` |
| `firecrawl_developer_search` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `76175243a28c` |
| `firecrawl_gov_search` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `c9a222c0a23e` |
| `firecrawl_interact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `71e74e04dc1a` |
| `firecrawl_interact_stop` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `6a5f8c90070a` |
| `firecrawl_map` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `06efb6754398` |
| `firecrawl_monitor_check` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `55e203d939f2` |
| `firecrawl_monitor_checks` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `94a1583fe906` |
| `firecrawl_monitor_create` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `830e025d36e5` |
| `firecrawl_monitor_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `824286844fbf` |
| `firecrawl_monitor_get` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `ba42174d79de` |
| `firecrawl_monitor_list` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `5e5fb3079f40` |
| `firecrawl_monitor_run` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `d43d069440bb` |
| `firecrawl_monitor_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `30208b8850dd` |
| `firecrawl_parse` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `ffea6e35af06` |
| `firecrawl_research_inspect_paper` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `7e8b29f83346` |
| `firecrawl_research_lookup_protein` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `4dd16b002881` |
| `firecrawl_research_read_paper` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `e5acfd58bdf9` |
| `firecrawl_research_related_papers` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `d55e9ea41257` |
| `firecrawl_research_search_papers` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `7f0ebd3a58ed` |
| `firecrawl_scrape` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `6c141e58442f` |
| `firecrawl_search` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `044a36b763c4` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_agent` | input_schema_changed (schema_other) | property 'schema' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_agent` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_crawl` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_crawl` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_find_tools` | input_schema_changed (schema_other) | property 'level' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_interact` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_interact` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_interact_stop` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_monitor_create` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_monitor_create` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_monitor_delete` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_monitor_run` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_monitor_update` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_monitor_update` | annotations_changed |  |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_parse` | input_schema_changed (schema_other) | property 'jsonOptions' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_scrape` | input_schema_changed (schema_other) | property 'alexandria' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_search` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-45 | `3.34.1` → `3.36.0` | `firecrawl_search` | output_schema_changed |  |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_agent` | input_schema_changed (schema_other) | property 'schema' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_crawl` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_find_tools` | input_schema_changed (schema_other) | property 'urls' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_find_tools` | output_schema_changed |  |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_interact` | description_changed | length 456 -&gt; 751 |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_interact` | input_schema_changed (schema_other) | property 'url': format removed; property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_map` | description_changed | length 601 -&gt; 665 |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_map` | input_schema_changed (schema_widened) | property 'url': format removed |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_monitor_create` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_monitor_update` | input_schema_changed (schema_other) | property 'body' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_parse` | input_schema_changed (schema_other) | property 'jsonOptions' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_research_inspect_paper` | output_schema_changed |  |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_research_related_papers` | output_schema_changed |  |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_research_search_papers` | description_changed | length 466 -&gt; 483 |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_research_search_papers` | input_schema_changed (schema_widened) | property 'sort' added (optional) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_research_search_papers` | output_schema_changed |  |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_scrape` | description_changed | length 1378 -&gt; 1447 |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_scrape` | input_schema_changed (schema_other) | property 'url': format removed; property 'alexandria' changed (annotations/descriptions) |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_scrape` | output_schema_changed |  |
| week 2026-46 | `3.36.0` → `3.38.0` | `firecrawl_search` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-47 | `3.38.0` → `3.40.0` | `alexandria_library_read` | tool_added |  |
| week 2026-47 | `3.38.0` → `3.40.0` | `alexandria_library_search` | tool_added |  |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_agent` | description_changed | length 1955 -&gt; 1981 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_agent` | input_schema_changed (schema_widened) | property 'zeroDataRetention' added (optional) |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_agent` | annotations_changed |  |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_crawl` | description_changed | length 476 -&gt; 584 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_crawl` | input_schema_changed (schema_other) | property 'zeroDataRetention' added (optional); property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_find_tools` | description_changed | length 992 -&gt; 905 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_find_tools` | output_schema_changed |  |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_interact` | description_changed | length 751 -&gt; 874 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_interact` | output_schema_changed |  |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_monitor_update` | description_changed | length 234 -&gt; 666 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_monitor_update` | input_schema_changed (schema_widened) | property 'cron' added (optional); property 'scheduleText' added (optional); property 'status' added (optional); property 'timezone' added (optional); property 'body' no longer required |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_scrape` | description_changed | length 1447 -&gt; 1414 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_scrape` | input_schema_changed (schema_other) | property 'jsonOptions' removed; property 'formats' changed (annotations/descriptions) |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_scrape` | output_schema_changed |  |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_search` | description_changed | length 2047 -&gt; 1977 |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_search` | input_schema_changed (schema_other) | property 'query' changed (annotations/descriptions) |
| week 2026-47 | `3.38.0` → `3.40.0` | `firecrawl_search` | output_schema_changed |  |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_lookup_protein` | tool_added |  |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_find_tools` | tool_removed |  |
| week 2026-48 | `3.40.0` → `3.41.0` | `alexandria_library_read` | description_changed | length 1499 -&gt; 1555 |
| week 2026-48 | `3.40.0` → `3.41.0` | `alexandria_library_search` | description_changed | length 1628 -&gt; 2029 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_agent` | description_changed | length 1981 -&gt; 1979 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_agent_status` | description_changed | length 531 -&gt; 529 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_check_crawl_status` | description_changed | length 164 -&gt; 162 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_crawl` | description_changed | length 584 -&gt; 582 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_credit_usage` | description_changed | length 1450 -&gt; 1448 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_developer_search` | description_changed | length 301 -&gt; 299 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_gov_search` | description_changed | length 1050 -&gt; 1048 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_interact` | description_changed | length 874 -&gt; 872 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_interact_stop` | description_changed | length 120 -&gt; 118 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_map` | description_changed | length 665 -&gt; 663 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_check` | description_changed | length 453 -&gt; 451 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_checks` | description_changed | length 161 -&gt; 159 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_create` | description_changed | length 640 -&gt; 638 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_delete` | description_changed | length 127 -&gt; 125 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_get` | description_changed | length 117 -&gt; 115 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_list` | description_changed | length 141 -&gt; 139 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_run` | description_changed | length 161 -&gt; 159 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_monitor_update` | description_changed | length 666 -&gt; 664 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_parse` | description_changed | length 936 -&gt; 934 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_inspect_paper` | description_changed | length 180 -&gt; 178 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_inspect_paper` | output_schema_changed |  |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_read_paper` | description_changed | length 239 -&gt; 237 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_related_papers` | description_changed | length 349 -&gt; 347 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_related_papers` | output_schema_changed |  |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_search_papers` | description_changed | length 483 -&gt; 569 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_research_search_papers` | output_schema_changed |  |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_scrape` | description_changed | length 1414 -&gt; 1192 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_scrape` | input_schema_changed (schema_other) | property 'alexandria' removed; property 'requestId' removed; property 'url' now required; property 'domainTools' changed (annotations/descriptions) |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_search` | description_changed | length 1977 -&gt; 1975 |
| week 2026-48 | `3.40.0` → `3.41.0` | `firecrawl_search` | output_schema_changed |  |
| week 2026-49 | `3.41.0` → `3.42.0` | `alexandria_library_search` | description_changed | length 2029 -&gt; 2033 |


