# Progress logging

Every generated project logs **what it is doing** to **stderr** so a long ingest
is not a silent wait. JSON / MCP stdio stay on **stdout**.

## Defaults

- On by default (`INFO`). `--quiet` → `WARNING` only.
- Configure in the Typer callback (`--verbose/--quiet`) and on FastAPI startup.
- Logger namespace: `<pkg>` (or `data_catalog_kb`). `httpx` / `httpcore` at WARNING.
- Never log `MCP_API_TOKEN` or other secrets.

## Required ingest lines

Log each of these at INFO:

- Starting crawl (bound URL, max_pages, max_depth) or starting file/dump ingest (path)
- Fetching robots.txt (webpage) and the outcome
- Waiting N seconds before the next request
- Fetching page (depth, index/max, URL) or reading file
- Skip reasons: already seen, max depth, robots, HTTP error, non-HTML
- Extracted title, chunk count, character count
- Embedding N chunks
- Loading embedding model from local cache vs downloading into `HF_HOME`
- Stored upserted|skipped for each URI
- Queued N new links
- Finished with visited / upserted / skipped counts
- Starting API ingest (base URL, locale)
- Fetching each API page and row counts
- API ingest finished (fetched / upserted / skipped)

## Search

Log query, limit, and hit count. Do not log the full chunk text at INFO.

## Tests

Unit-test that ingest emits "Starting crawl", "Fetching page", "Stored", and
"Crawl finished" (mock HTTP). Unit-test cache-hit vs download embedding messages.
Mock `sleep`; do not wait 5–15s in tests.
