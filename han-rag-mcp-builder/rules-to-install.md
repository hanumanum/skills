# Cursor rules to write into the generated project

Create `.cursor/rules/` and copy these files **verbatim**. Do not paraphrase.

## `.cursor/rules/tdd.mdc`

```markdown
---
description: Run tests after every code change; TDD for new behavior
alwaysApply: true
---

# TDD

- New behavior: failing test first, then implement, then green.
- After every code change, run the unit/integration tests that cover the edit.
- Full `uv run pytest -q` before calling the work done.
- Integration tests use real Postgres (Compose), not mocks.
```

## `.cursor/rules/migrations.mdc`

```markdown
---
description: Schema changes only through Alembic migrations
globs: "**/{alembic,models,src}/**/*.py"
alwaysApply: false
---

# Migrations

- Never CREATE/ALTER/DROP tables in application code or notebooks.
- Every model change is a new Alembic revision. Do not edit applied revisions.
- First migration enables `vector`. Chunk embeddings are `vector(1024)` unless
  `EMBEDDING_MODEL` dim is different — then a new revision.
- FTS on chunks uses text search config `simple`, not `english`.
- Update `docs/data-model.md` in the same change as the migration.
```

## `.cursor/rules/rag-armenian.mdc`

```markdown
---
description: Armenian embeddings, chunking, and hybrid retrieval
globs: "**/{chunking,embeddings,ingest,retrieval}/**/*.py"
alwaysApply: false
---

# Armenian RAG

- Default embedder: `Metric-AI/armenian-text-embeddings-2-large`.
- Load from `HF_HOME` with `local_files_only=True` first; download only on cache miss.
- Prefix passages with `passage: `, queries with `query: `. Normalize vectors.
- Sentence-split on U+0589 `։`. Do not treat ASCII `.` as sentence end.
- Chunk with the embedder tokenizer, ~300–400 tokens, max 512, 10–15% overlap.
- Keep `uri`, `heading_path`, `chunk_index` on every chunk.
- Upsert by URI + content hash; skip unchanged.
- Search is hybrid: pgvector cosine + FTS `simple`, RRF. Return text, uri,
  heading_path, score. No ingest MCP tool.
- Webpage crawl: one request at a time; random 5–15s `await` between calls.
- If the UI loads records over JSON, ingest those APIs too (paginate to the
  last page). `INGEST_MAX_PAGES` caps HTML only. Send locale cookies when the
  API returns null names without them.
- Bound source lives in env (`INGEST_START_URL` or `INGEST_SOURCE_PATH`).
  CLI `ingest` and HTTP `POST /ingest` have no URL/path/dump argument.
- Log crawl/embed/store/search progress to stderr at INFO. `--quiet` hides it.
  JSON and MCP stdio stay on stdout. Never log tokens.
```

## `.cursor/rules/mcp-auth.mdc`

```markdown
---
description: MCP tool surface and HTTP bearer auth
globs: "**/{api,mcp_server,auth}/**/*.py"
alwaysApply: false
---

# MCP and HTTP

- MCP tools: `search`, `fetch`, `list_sources` only.
- HTTP MCP and ingest/search REST require `Authorization: Bearer $MCP_API_TOKEN`.
- `GET /health` is unauthenticated.
- Never log tokens. Compare tokens in constant time.
```

## `.cursor/rules/secrets.mdc`

```markdown
---
description: Secrets stay out of git
alwaysApply: true
---

# Secrets

- `.env` is gitignored. Change secrets in `.env` and document names in `.env.example`.
- Never commit tokens, database passwords, or Hugging Face keys.
```
