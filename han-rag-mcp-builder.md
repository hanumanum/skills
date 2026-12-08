# han-rag-mcp-builder

Scaffold a new RAG + MCP project (Postgres/pgvector, FastAPI, Alembic, CLI
ingest, MCP stdio + HTTP).

`disable-model-invocation: true`, so a casual mention of RAG does not start it.
Open the folder that should **contain** the new project (or name a path) and
invoke the skill by name.

```text
/han-rag-mcp-builder
```

The agent interviews once (name, source type, locator, crawl bounds if web),
writes the locator into `.env` as the bound source (CLI ingest has no URL/path
argument), proposes database models, waits for confirm before migrations, and
writes `docs/data-model.md`, `docs/ingestion.md`, and `docs/rag-mcp.md`.
Defaults are locked in the skill: ATE-2-large
embeddings, Armenian `։` chunking, hybrid search, TDD, bearer-token HTTP,
verbose stderr progress logs.
