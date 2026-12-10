# Ingestion

How the bound source becomes rows in Postgres. CLI and HTTP (webpage) share
one pipeline. The locator lives in `.env` (`INGEST_START_URL` or
`INGEST_SOURCE_PATH`). No locator argument on CLI or HTTP.

```bash
uv run <pkg> ingest
```

Progress on **stderr**. JSON counts on stdout. Ingest is **not** an MCP tool.

## Flow

```mermaid
flowchart TD
  start[Read bound source from env]
  fetch[Fetch next record / page]
  extract[Extract text and structure]
  hash[Content hash]
  skip{Unchanged?}
  chunk[Chunk: headings + Armenian ։]
  embed[passage: embeddings]
  upsert[Upsert sources / documents / chunks]
  domain[Upsert domain tables]
  done[Log visited / upserted / skipped]

  start --> fetch --> extract --> hash --> skip
  skip -->|yes| domain
  skip -->|no| chunk --> embed --> upsert --> domain --> fetch
  fetch -->|cap or empty| done
```

Fill in project-specific crawl/file/dump rules, delays, and URL/path → table
mapping (link [data-model.md](data-model.md)).

## Required behavior to document

- Bound source and caps from env
- Webpage: robots.txt, same host, one request, random 5–15s wait
- Skip by content hash
- Chunking and `passage:` embed; local `HF_HOME` cache
- Domain parse after RAG upsert
- Idempotent re-run
- If the site is an SPA: JSON API pagination, locale cookie, domain+RAG
  upsert; HTML max_pages does not cap API collections
