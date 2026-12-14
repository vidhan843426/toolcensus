# `firecrawl-mcp`

| | |
|---|---|
| Latest observed version | `3.43.1` |
| Status | ok |
| Weekly downloads | 153635 |
| Protocol version | 2025-11-25 |
| Registry entry | not listed |
| Surface hash | `sha256:f1c86b2ccb4a9d49` |

!!! tip "Improvement hints"
    - Consider listing the server in the official MCP Registry.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 2 |
| `releases_last_90d` | 41 |
| `median_days_between_releases` | 0.57 |
| `repo_linked` | True |
| `registry_listed` | False |



## Tools (28)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `alexandria_library_read` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `08085d6b107b` |
| `alexandria_library_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `1f6d99fab24f` |
| `firecrawl_agent` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `50a32bd910e7` |
| `firecrawl_agent_status` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `59f306cd4fdc` |
| `firecrawl_check_crawl_status` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `c3be958333ac` |
| `firecrawl_crawl` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `58fbb7c780c8` |
| `firecrawl_credit_usage` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `bc14c2688bc2` |
| `firecrawl_developer_search` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `4b2b147cd165` |
| `firecrawl_gov_search` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `cc8fa1e6da24` |
| `firecrawl_interact` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `a57228773e3b` |
| `firecrawl_interact_stop` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `67a3ed8c413e` |
| `firecrawl_map` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `fba510f3690e` |
| `firecrawl_monitor_check` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `870a1bd12834` |
| `firecrawl_monitor_checks` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `ba6bf5722981` |
| `firecrawl_monitor_create` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `5e7a1474da32` |
| `firecrawl_monitor_delete` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `e9185a590cef` |
| `firecrawl_monitor_get` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `f2cc2cde977f` |
| `firecrawl_monitor_list` | destructiveHint, openWorldHint, readOnlyHint | no | yes | `de779f786bd1` |
| `firecrawl_monitor_run` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `88bcca9f2473` |
| `firecrawl_monitor_update` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `2bd33f666fc0` |
| `firecrawl_parse` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `939f37532e7c` |
| `firecrawl_research_inspect_paper` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `ec36639551c8` |
| `firecrawl_research_lookup_protein` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `3f007bc14f92` |
| `firecrawl_research_read_paper` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `e15988a17224` |
| `firecrawl_research_related_papers` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `356b17dbdadb` |
| `firecrawl_research_search_papers` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `ec6f79891804` |
| `firecrawl_scrape` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `6d4c54a84387` |
| `firecrawl_search` | destructiveHint, openWorldHint, readOnlyHint | yes | yes | `ed407b5cea85` |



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
| week 2026-51 | `3.42.0` → `3.43.1` | `alexandria_library_read` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `alexandria_library_search` | description_changed | length 2033 -&gt; 2046 |
| week 2026-51 | `3.42.0` → `3.43.1` | `alexandria_library_search` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_agent` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_agent_status` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_check_crawl_status` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_crawl` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_crawl` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_credit_usage` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_developer_search` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_gov_search` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_interact` | input_schema_changed (schema_other) | property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_interact` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_interact_stop` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_map` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_check` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_checks` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_create` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_delete` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_get` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_list` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_run` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_monitor_update` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_parse` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_inspect_paper` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_lookup_protein` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_read_paper` | description_changed | length 237 -&gt; 472 |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_read_paper` | input_schema_changed (schema_widened) | property 'includeText' added (optional); property 'offset' added (optional) |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_read_paper` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_related_papers` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_search_papers` | description_changed | length 569 -&gt; 622 |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_research_search_papers` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_scrape` | description_changed | length 1192 -&gt; 1375 |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_scrape` | input_schema_changed (schema_other) | property 'queryOptions' removed; property 'timeout' removed; property 'formats' changed (annotations/descriptions) |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_scrape` | output_schema_changed |  |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_search` | input_schema_changed (schema_other) | property 'enrichment' added (optional); property 'scrapeOptions' changed (annotations/descriptions) |
| week 2026-51 | `3.42.0` → `3.43.1` | `firecrawl_search` | output_schema_changed |  |


