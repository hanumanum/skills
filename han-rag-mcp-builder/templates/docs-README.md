# Documentation

Index for this RAG + MCP project. Keep runbooks here as the system grows.

- [Data model](data-model.md) — RAG tables and domain entities
- [Ingestion](ingestion.md) — crawl/file ingest pipeline
- [MCP and RAG](rag-mcp.md) — search / fetch / list_sources

## Local setup

1. Copy `.env.example` to `.env` and set `MCP_API_TOKEN`.
2. `docker compose up -d db`
3. `uv sync`
4. `uv run alembic upgrade head`
5. Ingest from the bound source in `.env` (`uv run <pkg> ingest`). Webpage:
   `INGEST_START_URL`. Files / dumps / other: `INGEST_SOURCE_PATH`. HTTP
   `POST /ingest` is webpage-only and uses the same env URL (no body locator).
6. Query via CLI, MCP stdio (`<pkg> mcp`), or HTTP on port 8000.

Ingest and search print progress to stderr (pages fetched, waits, embed cache
vs download, stored vs skipped, API pages). `--quiet` hides INFO. JSON stays
on stdout. Webpage projects also paginate JSON APIs the UI uses; HTML
`INGEST_MAX_PAGES` does not cap those collections.

## HTTP

- `GET /health` — no auth
- OpenAPI — `/docs`
- MCP Streamable HTTP — `/mcp` (bearer token)
- Search / fetch / sources — bearer token

## Notes

Embeddings default to `Metric-AI/armenian-text-embeddings-2-large` (1024-d).
First run downloads ~2GB into `HF_HOME/hub`. Later runs load from disk
(`local_files_only`); empty project cache falls back to `~/.cache/huggingface`.
