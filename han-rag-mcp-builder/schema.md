# Schema and migrations

No DDL outside Alembic. App startup may `alembic upgrade head` only if the user
wants it; default is: migrate explicitly (`uv run alembic upgrade head`).

## Required RAG tables (every project)

Use UUID PKs. Timestamps in UTC.

**sources**

- `id`, `uri` (unique), `kind` (`webpage` | `api` | `file` | `dump` | `other`), `content_hash`,
  `fetched_at`, `metadata` JSONB

**documents**

- `id`, `source_id` FK, `uri` (unique), `title`, `text`, `content_hash`,
  `heading_tree` JSONB, `metadata` JSONB, `updated_at`

**chunks**

- `id`, `document_id` FK on delete cascade, `chunk_index` int,
  `heading_path` text, `text`, `content_hash`,
  `embedding vector(1024)` not null after embed,
  `tsv` tsvector generated from `text` with config `'simple'`
  (Postgres has no Armenian stemmer — do not use `english`),
  unique (`document_id`, `chunk_index`)

Indexes:

- HNSW on `chunks.embedding` (`vector_cosine_ops`)
- GIN on `chunks.tsv`
- btree on `sources.uri`, `documents.uri`, `chunks.content_hash`

## Domain tables

Add tables for repeating entities found in the sample (events, people, products,
articles, …). Keep them separate from chunks. Link with FKs when a document
describes an entity (`document_id` or `source_uri`).

## docs/data-model.md (required)

After the user confirms models (and after every later migration), write
[docs/data-model.md](templates/docs-data-model.md) in the generated project:

- RAG tables (always)
- Domain tables from the interview
- Mermaid `erDiagram` of FKs
- Column / key tables
- How ingest maps source records onto tables

Link it from `docs/README.md`. Keep it in the same change as Alembic revisions.
Do not leave it as a stub after models exist.

## Propose-then-wait

Show a markdown table of each relation: columns, types, uniques, FKs, indexes.
Wait for confirm. Then: failing migration tests → Alembic revision → upgrade in
test DB → green.

## Alembic

- Autogenerate from SQLAlchemy models is allowed; **review** the revision.
- Enable pgvector in a first migration: `CREATE EXTENSION IF NOT EXISTS vector;`
- Never edit an applied revision; add a new one.
- Integration tests run migrations from empty Postgres (Compose `db` or
  pytest fixture against `DATABASE_URL`).
