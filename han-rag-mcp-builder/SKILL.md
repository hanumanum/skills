---
name: han-rag-mcp-builder
description: >-
  Scaffolds a new RAG + MCP project with Postgres/pgvector, FastAPI, Alembic,
  CLI ingest, MCP stdio and HTTP (bearer token), hybrid search, Armenian-aware
  chunking, and TDD. Use when the user invokes /han-rag-mcp-builder or asks to
  create, scaffold, or build a RAG system, knowledge-base MCP, or ingest+search
  MCP server.
disable-model-invocation: true
---

# RAG + MCP builder

Scaffold a **new** RAG + MCP codebase in the directory the user names. Do not
implement this stack inside the current workspace unless they said to.

Read this file first. Read linked files only when that step starts.

## Locked defaults — do not re-ask

| Topic | Value |
| --- | --- |
| Language | Python 3.12, FastAPI, official MCP SDK, Alembic, pytest, uv |
| Storage | Postgres + pgvector in the same database, Docker Compose + Dockerfile |
| Embeddings | `Metric-AI/armenian-text-embeddings-2-large` locally; `query:` / `passage:` prefixes; override via `.env` |
| Vector dim | 1024 |
| MCP tools | `search`, `fetch`, `list_sources` only. Ingest is **not** an MCP tool |
| Source | Bound at setup. Interview locator is written to `.env` and never passed as a CLI or HTTP argument. Webpage → `INGEST_START_URL`; files / dumps / other → `INGEST_SOURCE_PATH` (or the locator env named in [ingestion.md](ingestion.md)). One project, one bound source |
| Webpage ingest | Bounded same-host HTML crawl **and** JSON APIs the site uses (SPA XHR). HTML: robots.txt, max pages, max depth, one request, random 5–15s wait. API: paginate collections, same delay; not capped by max_pages. Map JSON to domain tables + RAG documents |
| Other ingest | CLI only (same bound source from env; no locator argument) |
| Chunking | Heading-aware; sentence-split on Armenian `։` (U+0589), not ASCII `.`; embedder tokenizer; ~300–400 tokens; 10–15% overlap; store URI + heading path + chunk index |
| Re-ingest | Upsert by source URI + content hash; skip unchanged; replace changed |
| Retrieval | Hybrid (pgvector + Postgres FTS `simple`); return text + URI + heading + score; no reranker |
| Schema changes | Alembic migrations only. Keep [docs/data-model.md](templates/docs-data-model.md) in the generated repo in sync |
| Tests | TDD. Unit + integration. Run relevant tests after **every** code change. CI uses `EMBEDDING_MODEL=fake` |
| Logging | Verbose progress to **stderr** by default (crawl, waits, embed cache vs download, store, search). JSON/MCP on stdout. `--quiet` hides INFO. Never log tokens. See [logging.md](logging.md) |
| Ops | docker-compose, `.env.example`, GitHub Actions, OpenAPI, `GET /health` |
| Auth | HTTP MCP and HTTP ingest: `Authorization: Bearer $MCP_API_TOKEN` from `.env` |

Do not offer OpenAI embeddings as the default. Do not add ingest as an MCP tool.
Do not change tables with `CREATE TABLE` in app startup.

## Interview (once), then stop for model confirm

Ask **only** these, in one message. Do not ask stack, embeddings, MCP tools, or ops.

1. **Target directory** and project name
2. **Source type**: `webpage` | `files` | `dump` | `other` (user describes)
3. **Source location** (bound into `.env`; never a CLI/HTTP argument): start URL, filesystem path, dump path, or other locator
4. If webpage: **max_pages** (default 50) and **max_depth** (default 2). If
   listings are a SPA (almost no `<a href>`), ingest the JSON APIs too —
   paginate every collection; `max_pages` is HTML-only.

Then generate the repo skeleton (step 1–3 below). Write the locator into
`.env` and `.env.example` as the bound source. Sample the source, infer
domain tables **plus** the required RAG tables in [schema.md](schema.md).
**Show the proposed models and wait.** Do not write migrations until the user
confirms or edits the model.

## Hard rules

1. `git init` and `.gitignore` before any other files.
2. Never commit `.env`. Copy [templates/env.example](templates/env.example).
3. After every code change, run the tests that cover it. Do not proceed on red.
4. Write failing tests first for new behavior ([tdd.md](tdd.md)).
5. Install project Cursor rules from [rules-to-install.md](rules-to-install.md) before handing off.
6. Prefer copying templates over inventing Docker/CI/gitignore.
7. Never add a source locator (URL, path, dump) to CLI or HTTP ingest. Bound source lives in env.

## Workflow

Copy and track:

```
RAG+MCP progress:
- [ ] 0. Interview
- [ ] 1. git init + .gitignore
- [ ] 2. docs/ + README + data-model.md, ingestion.md, rag-mcp.md stubs
- [ ] 3. Compose, Dockerfile, pyproject, .env.example (bound source)
- [ ] 4. Sample source → propose models → WAIT for confirm
- [ ] 5. TDD: RAG tables + domain models via Alembic; complete docs/data-model.md
- [ ] 6. Chunking + embeddings + upsert ingest CLI (HTML + JSON APIs if SPA); fill docs/ingestion.md
- [ ] 7. Webpage HTTP ingest (only if source is webpage)
- [ ] 8. Hybrid retrieval
- [ ] 9. MCP stdio + HTTP + CLI for search/fetch/list_sources; fill docs/rag-mcp.md
- [ ] 10. FastAPI /health + OpenAPI; bearer auth on MCP HTTP and ingest HTTP
- [ ] 11. GitHub Actions
- [ ] 12. Cursor rules
- [ ] 13. Root README + docs/README how to run, ingest, query
```

### 1. Git

```bash
git init
```

Copy [templates/gitignore](templates/gitignore) to `.gitignore`.

### 2. Docs

Create `docs/` and `docs/README.md` from [templates/docs-README.md](templates/docs-README.md).
Copy [templates/docs-data-model.md](templates/docs-data-model.md) to `docs/data-model.md`
(RAG tables now; domain section after the user confirms). Copy
[templates/docs-ingestion.md](templates/docs-ingestion.md) and
[templates/docs-rag-mcp.md](templates/docs-rag-mcp.md); fill them when ingest
and MCP exist (project-specific source mapping and tool names). Write a root
`README.md` (what it is, how to run). Link all three docs from both READMEs.

### 3. Runtime skeleton

Copy:

- [templates/docker-compose.yml](templates/docker-compose.yml)
- [templates/Dockerfile](templates/Dockerfile)
- [templates/env.example](templates/env.example) → `.env.example` and a local `.env` (untracked)
- [templates/github-workflows/test.yml](templates/github-workflows/test.yml)

Fill `INGEST_SOURCE_KIND` and the matching locator (`INGEST_START_URL` or
`INGEST_SOURCE_PATH`) from the interview. Leave unused locator vars empty.
Generate `pyproject.toml` from [stack.md](stack.md). Use **uv**. Package layout is in stack.md.

### 4. Infer models

Fetch a sample (a few pages, files, or records). If webpage, also inspect JS
(`baseURL`, `/api/...`) or the Network tab for JSON collections and include
those entities. Infer repeating entities.
Always include required RAG tables from [schema.md](schema.md). Present columns,
FKs, indexes. Wait. After confirm + migrations, fill `docs/data-model.md` (do
not leave the domain section as a stub).

### 5–11. Implement behind tests

Follow [tdd.md](tdd.md). Then:

- Schema/migrations: [schema.md](schema.md)
- Ingest/chunking: [ingestion.md](ingestion.md)
- Progress logs: [logging.md](logging.md)
- MCP + HTTP + CLI: [mcp-api.md](mcp-api.md)

### 12. Rules

Write `.cursor/rules/*.mdc` exactly as in [rules-to-install.md](rules-to-install.md).

## Additional resources

- Stack and layout: [stack.md](stack.md)
- Ingest, crawl, Armenian chunking: [ingestion.md](ingestion.md)
- Progress logs: [logging.md](logging.md)
- Models and Alembic: [schema.md](schema.md)
- Data model doc template: [templates/docs-data-model.md](templates/docs-data-model.md)
- Ingestion doc: [templates/docs-ingestion.md](templates/docs-ingestion.md)
- MCP/RAG doc: [templates/docs-rag-mcp.md](templates/docs-rag-mcp.md)
- MCP / CLI / HTTP: [mcp-api.md](mcp-api.md)
- TDD loop: [tdd.md](tdd.md)
- Project rules to install: [rules-to-install.md](rules-to-install.md)
