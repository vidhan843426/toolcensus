# `@brightdata/mcp`

| | |
|---|---|
| Latest observed version | `5.0.0` |
| Status | ok |
| Weekly downloads | 18779 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.brightdata/brightdata-mcp |
| Surface hash | `sha256:1192047b00409744` |

!!! tip "Improvement hints"
    - Consider `additionalProperties: false` on the input schema of 25 tool(s) so unexpected arguments are rejected.



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 4 |
| `maintainer_count` | 6 |
| `releases_last_90d` | 20 |
| `median_days_between_releases` | 3.54 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (33)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `ask_brightdata_assistant` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `afcd34f653aa` |
| `business_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `719d97c7e058` |
| `chatgpt_ai_insights` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `cd6e97b51050` |
| `collect_dataset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `52b411d82e49` |
| `get_scraper_details` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bd732f91af39` |
| `get_scraper_progress` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `93ad6a07d814` |
| `get_scraper_results` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `2d4ff1332d56` |
| `list_dataset_fields` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `51db7f1c0f3b` |
| `list_marketplace_datasets` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `23c2c7a3ea2c` |
| `query_dataset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `c984241b17cd` |
| `refresh_scrapers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `98f39766a58c` |
| `run_scraper` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e741856f16b9` |
| `scrape_batch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `78a3bdd6bfb2` |
| `scraping_browser_click_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `dd2cd5fffab7` |
| `scraping_browser_fill_form` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `e9abc6a7e861` |
| `scraping_browser_get_html` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `c8cb43e4e9e9` |
| `scraping_browser_get_text` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `4268e8792108` |
| `scraping_browser_go_back` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f050ef326d4f` |
| `scraping_browser_go_forward` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `f70926958c28` |
| `scraping_browser_hover_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `adc3705a8d42` |
| `scraping_browser_navigate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `bc2431a12af6` |
| `scraping_browser_network_requests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `effaea05dd7c` |
| `scraping_browser_screenshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `ff7521f72024` |
| `scraping_browser_scroll` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `b6c73b986dfe` |
| `scraping_browser_scroll_to_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `69f857ee3a4a` |
| `scraping_browser_snapshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | no | `33789a3bf251` |
| `scraping_browser_type_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `adb78c476e2e` |
| `scraping_browser_wait_for_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `58702287b3a1` |
| `search_dataset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `ef83e066b9d0` |
| `search_engine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bd4486f83c0f` |
| `search_engine_batch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `6e63649a5cee` |
| `search_scrapers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `36840819fef2` |
| `web_fetch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | no | `3cc2f4422726` |



## Change history

| Observed | Version | Tool | Change | Details |
|---|---|---|---|---|
| week 2026-46 | `4.3.0` → `4.7.0` | `extract` | tool_removed |  |
| week 2026-46 | `4.3.0` → `4.7.0` | `scrape_as_html` | tool_removed |  |
| week 2026-46 | `4.3.0` → `4.7.0` | `scrape_as_markdown` | description_changed | length 465 -&gt; 492 |
| week 2026-46 | `4.3.0` → `4.7.0` | `scrape_batch` | description_changed | length 555 -&gt; 615 |
| week 2026-46 | `4.3.0` → `4.7.0` | `scraping_browser_navigate` | input_schema_changed (schema_narrowed) | property 'url': pattern added; property 'url': format added |
| week 2026-46 | `4.3.0` → `4.7.0` | `search_engine` | description_changed | length 185 -&gt; 150 |
| week 2026-46 | `4.3.0` → `4.7.0` | `search_engine` | input_schema_changed (schema_other) | property 'query': minLength added; property 'page' changed (annotations/descriptions) |
| week 2026-46 | `4.3.0` → `4.7.0` | `search_engine_batch` | description_changed | length 220 -&gt; 220 |
| week 2026-46 | `4.3.0` → `4.7.0` | `search_engine_batch` | input_schema_changed (schema_other) | property 'queries' changed (annotations/descriptions) |
| week 2026-47 | `4.7.0` → `4.8.0` | `scrape_as_markdown` | description_changed | length 492 -&gt; 636 |
| week 2026-47 | `4.7.0` → `4.8.0` | `scrape_as_markdown` | input_schema_changed (schema_widened) | property 'snapshot_id' added (optional); property 'start' added (optional) |
| week 2026-47 | `4.7.0` → `4.8.0` | `scrape_batch` | description_changed | length 615 -&gt; 827 |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_hover_ref` | tool_added |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `ask_brightdata_assistant` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `business_search` | input_schema_changed (schema_other) | property 'limit' changed (annotations/descriptions) |
| week 2026-50 | `4.10.0` → `4.12.0` | `business_search` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `chatgpt_ai_insights` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `get_scraper_details` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `get_scraper_progress` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `get_scraper_results` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `list_dataset_fields` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `refresh_scrapers` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `run_scraper` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scrape_batch` | input_schema_changed (schema_widened) | property 'country' added (optional) |
| week 2026-50 | `4.10.0` → `4.12.0` | `scrape_batch` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_click_ref` | input_schema_changed (schema_widened) | property 'force' added (optional) |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_click_ref` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_fill_form` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_get_html` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_get_text` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_go_back` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_go_forward` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_navigate` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_network_requests` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_screenshot` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_scroll` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_scroll_to_ref` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_snapshot` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_type_ref` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `scraping_browser_wait_for_ref` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `search_dataset` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `search_engine` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `search_engine_batch` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `search_scrapers` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `session_stats` | annotations_changed |  |
| week 2026-50 | `4.10.0` → `4.12.0` | `web_fetch` | input_schema_changed (schema_widened) | property 'country' added (optional) |
| week 2026-50 | `4.10.0` → `4.12.0` | `web_fetch` | annotations_changed |  |
| week 2026-51 | `4.12.0` → `5.0.0` | `collect_dataset` | tool_added |  |
| week 2026-51 | `4.12.0` → `5.0.0` | `list_marketplace_datasets` | tool_added |  |
| week 2026-51 | `4.12.0` → `5.0.0` | `query_dataset` | tool_added |  |
| week 2026-51 | `4.12.0` → `5.0.0` | `session_stats` | tool_removed |  |
| week 2026-51 | `4.12.0` → `5.0.0` | `ask_brightdata_assistant` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `business_search` | input_schema_changed (schema_other) | property 'query' changed (annotations/descriptions) |
| week 2026-51 | `4.12.0` → `5.0.0` | `chatgpt_ai_insights` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `get_scraper_details` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `get_scraper_progress` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `get_scraper_results` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `list_dataset_fields` | description_changed | length 377 -&gt; 439 |
| week 2026-51 | `4.12.0` → `5.0.0` | `list_dataset_fields` | input_schema_changed (schema_widened) | additionalProperties loosened; property 'dataset_id': enum constraint removed |
| week 2026-51 | `4.12.0` → `5.0.0` | `refresh_scrapers` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `run_scraper` | input_schema_changed (schema_other) | additionalProperties loosened; property 'input' changed (annotations/descriptions) |
| week 2026-51 | `4.12.0` → `5.0.0` | `scrape_batch` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_click_ref` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_fill_form` | input_schema_changed (schema_other) | additionalProperties loosened; property 'fields' changed (annotations/descriptions) |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_get_html` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_get_text` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_go_back` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_go_forward` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_hover_ref` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_navigate` | input_schema_changed (schema_widened) | additionalProperties loosened; property 'url': format removed |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_network_requests` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_screenshot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_scroll` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_scroll_to_ref` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_snapshot` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_type_ref` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `scraping_browser_wait_for_ref` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `search_dataset` | description_changed | length 706 -&gt; 748 |
| week 2026-51 | `4.12.0` → `5.0.0` | `search_dataset` | input_schema_changed (schema_other) | additionalProperties loosened; property 'filter' changed (annotations/descriptions) |
| week 2026-51 | `4.12.0` → `5.0.0` | `search_engine` | input_schema_changed (schema_narrowed) | property 'page': maximum added |
| week 2026-51 | `4.12.0` → `5.0.0` | `search_engine_batch` | input_schema_changed (schema_other) | additionalProperties loosened; property 'queries' changed (annotations/descriptions) |
| week 2026-51 | `4.12.0` → `5.0.0` | `search_scrapers` | input_schema_changed (schema_widened) | additionalProperties loosened |
| week 2026-51 | `4.12.0` → `5.0.0` | `web_fetch` | input_schema_changed (schema_other) | additionalProperties loosened; property 'start': maximum added |


