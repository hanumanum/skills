# Data model

Postgres + pgvector. UUID primary keys. Timestamps in UTC.
Source of truth: SQLAlchemy models and Alembic versions. Schema changes are
migrations only; update this file in the same change.

Ingest upserts by URI + content hash. Unchanged documents skip rewriting chunks.

## RAG corpus

```mermaid
erDiagram
  sources ||--o{ documents : contains
  documents ||--o{ chunks : splits_into
  sources {
    uuid id PK
    text uri UK
    string kind
    text content_hash
    timestamptz fetched_at
    jsonb metadata
  }
  documents {
    uuid id PK
    uuid source_id FK
    text uri UK
    text title
    text text
    text content_hash
    jsonb heading_tree
    jsonb metadata
    timestamptz updated_at
  }
  chunks {
    uuid id PK
    uuid document_id FK
    int chunk_index
    text heading_path
    text text
    text content_hash
    vector embedding
    tsvector tsv
  }
```

| Table | Columns | Keys / indexes |
| --- | --- | --- |
| `sources` | `id`, `uri`, `kind` (`webpage` \| `file` \| `dump` \| `other`), `content_hash`, `fetched_at`, `metadata` JSONB | PK `id`; unique `uri` |
| `documents` | `id`, `source_id`, `uri`, `title`, `text`, `content_hash`, `heading_tree` JSONB, `metadata` JSONB, `updated_at` | PK `id`; unique `uri`; FK `source_id` → `sources` |
| `chunks` | `id`, `document_id`, `chunk_index`, `heading_path`, `text`, `content_hash`, `embedding vector(1024)`, `tsv` (generated `simple`) | PK `id`; unique (`document_id`, `chunk_index`); FK `document_id` → `documents` ON DELETE CASCADE; HNSW cosine on `embedding`; GIN on `tsv` |

`tsv` uses text search config `simple` (no Armenian stemmer). Hybrid search: cosine + FTS, RRF.

## Domain

Replace this section with the confirmed domain tables (columns, FKs, uniques)
and a Mermaid `erDiagram`. Link domain rows to `documents` when a crawled or
imported record has a backing page.

## Ingest mapping

| Source locator / path | Domain writes |
| --- | --- |
| _(fill)_ | _(which tables ingest fills)_ |
