# TDD

For every new behavior:

1. Write a failing unit or integration test.
2. Run it; confirm red.
3. Implement the minimum.
4. Run it; confirm green.
5. After **any** later edit, re-run the tests that cover the touched code (file
   or module). Before handoff, run the full suite.

Do not commit to continuing implementation while tests are red, except the
intentional first fail.

## Unit vs integration

**Unit** (no Docker): chunking (including `։` vs `.`), RRF fusion, hash skip
logic, auth header parsing, robots/host allow, CLI parsers (ingest has **no**
locator argument; reads bound source from env), crawl delay sampler (values in
[5, 15]; mock `sleep` so tests do not wait), ingest/embed **progress log**
lines (caplog; see [logging.md](logging.md)).

**Integration** (Postgres from Compose): Alembic from empty DB, upsert/replace
chunks, hybrid search returns the seeded Armenian fixture, HTTP 401 without
token, HTTP 200 `/health`, MCP tool list.

Seed at least one Armenian document that uses `։` so chunk tests are real.

Default test embedder is a **deterministic fake** (hash text → 1024-d unit
vector) so CI does not download ATE-2. Production default remains ATE-2-large.
Gate real-model tests with `@pytest.mark.slow` and do not run them in GitHub
Actions.

## Commands

```bash
uv run pytest tests/unit -q
uv run pytest tests/integration -q
uv run pytest -q
```

Integration tests skip (or fail clearly) if `DATABASE_URL` is unreachable —
tell the user to `docker compose up -d db` first; do not mock Postgres for
integration tests.

GitHub Actions: start pgvector service, `uv sync`, `alembic upgrade head`,
`pytest`. See [templates/github-workflows/test.yml](templates/github-workflows/test.yml).
