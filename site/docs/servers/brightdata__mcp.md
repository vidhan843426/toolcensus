# `@brightdata/mcp`

| | |
|---|---|
| Latest observed version | `4.12.0` |
| Status | ok |
| Weekly downloads | 16657 |
| Protocol version | 2025-11-25 |
| Registry entry | io.github.brightdata/brightdata-mcp |
| Surface hash | `sha256:5835b64e3bbdca64` |



## Supply-chain signals

| Signal | Value |
|---|---|
| `has_provenance` | True |
| `has_install_scripts` | False |
| `install_scripts` | — |
| `direct_dependency_count` | 5 |
| `maintainer_count` | 6 |
| `releases_last_90d` | 20 |
| `median_days_between_releases` | 3.24 |
| `repo_linked` | True |
| `registry_listed` | True |



## Tools (31)

| Tool | Annotations | Required declared | additionalProperties false | Tool hash |
|---|---|---|---|---|
| `ask_brightdata_assistant` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f36211084f7f` |
| `business_search` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `63b01e33ad45` |
| `chatgpt_ai_insights` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `233048e98ae1` |
| `get_scraper_details` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f7291ae1d0d3` |
| `get_scraper_progress` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `cd7303453941` |
| `get_scraper_results` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `4644316722b0` |
| `list_dataset_fields` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0184799fa4ef` |
| `refresh_scrapers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `01e7fff91b9f` |
| `run_scraper` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9eb98135f924` |
| `scrape_batch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `bcaddb468c4c` |
| `scraping_browser_click_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `03ec6855420d` |
| `scraping_browser_fill_form` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b2615c771ded` |
| `scraping_browser_get_html` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `c05b249e906d` |
| `scraping_browser_get_text` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `6be616f7da29` |
| `scraping_browser_go_back` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `55afbe0d50f5` |
| `scraping_browser_go_forward` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `24c2f46a3a53` |
| `scraping_browser_hover_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `288970c733b8` |
| `scraping_browser_navigate` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `548b43defbf3` |
| `scraping_browser_network_requests` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `f314cd36ae88` |
| `scraping_browser_screenshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `c4a38766e53b` |
| `scraping_browser_scroll` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `884c287fd00f` |
| `scraping_browser_scroll_to_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `7ab8124b5f0d` |
| `scraping_browser_snapshot` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `802aedeba904` |
| `scraping_browser_type_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `f4c0483c3cd1` |
| `scraping_browser_wait_for_ref` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `b167c372308e` |
| `search_dataset` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `8d7cc752ac20` |
| `search_engine` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `aed672ebee03` |
| `search_engine_batch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `9ec6b7d9be24` |
| `search_scrapers` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `5bf7df81c9a0` |
| `session_stats` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | no | yes | `6d2c28cd9176` |
| `web_fetch` | destructiveHint, idempotentHint, openWorldHint, readOnlyHint | yes | yes | `0c54ba77fc74` |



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


