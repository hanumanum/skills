# Generated stack

Python 3.12. Package manager: **uv**. App server: FastAPI + uvicorn. MCP: official
`mcp` Python SDK. ORM/migrations: SQLAlchemy 2.x + Alembic. Tests: pytest,
pytest-asyncio, httpx. Postgres client: psycopg (v3). Vectors: pgvector.
Embeddings: `sentence-transformers` loading `Metric-AI/armenian-text-embeddings-2-large`.
Crawl (webpage only): `httpx` + `beautifulsoup4` + `robotexclusionrulesparser` (or
`protego`). HTML text: markdownify or trafilatura.

## Layout

```
<project>/
  .gitignore
  .env.example
  README.md
  docs/README.md
  pyproject.toml
  docker-compose.yml
  Dockerfile
  alembic.ini
  alembic/env.py
  alembic/versions/
  src/<pkg>/
    api/          # FastAPI app, /health, OpenAPI, ingest HTTP if webpage
    mcp_server/   # stdio + Streamable HTTP MCP
    cli.py        # typer; --verbose/--quiet; logs to stderr
    log.py        # configure_logging; INFO progress on stderr
    ingest/
    chunking/
    embeddings/
    retrieval/
    models/
    auth.py
  tests/unit/
  tests/integration/
  .github/workflows/test.yml
  .cursor/rules/
```

`<pkg>` is a short Python name derived from the project name.

## pyproject extras

Dev: `pytest`, `pytest-asyncio`, `httpx`. Runtime as above. Python `>=3.12`.
Script entry: `<pkg> = "<pkg>.cli:app"` (Typer).

## Docker

- Compose service `db`: `pgvector/pgvector:pg17`, healthcheck, named volume.
- Compose service `api`: build Dockerfile, `env_file: .env`, depends on healthy db.
- App image: Python 3.12-slim, `uv sync --frozen` (or install from pyproject),
  expose 8000. Substitute `<pkg>` in the template Dockerfile CMD with the real
  package name.
- Mount or cache Hugging Face models (`HF_HOME`) so ATE-2 is not re-downloaded
  every start. Set `os.environ["HF_HOME"]` from settings before loading
  SentenceTransformer. Try `local_files_only=True` first; download only on
  cache miss. If the configured cache dir has no `hub/models--*` snapshots,
  reuse `~/.cache/huggingface`.

## Config from env

See [templates/env.example](templates/env.example). Fail fast if `MCP_API_TOKEN` or `DATABASE_URL` is missing when serving HTTP.

Ingest locator is env-only: `INGEST_START_URL` (webpage) or `INGEST_SOURCE_PATH`
(files, dumps, other). Settings must load these. CLI/HTTP ingest must not
require a locator argument. Webpage JSON APIs: `INGEST_API_ENABLED`,
`INGEST_API_BASE`, `INGEST_API_LOCALE`, `INGEST_API_PER_PAGE`.

`EMBEDDING_MODEL=fake` must produce normalized 1024-d vectors without loading
Hugging Face weights (tests/CI only).
