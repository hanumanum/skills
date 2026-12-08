# MCP, CLI, HTTP

## Tools (MCP + CLI + HTTP JSON)

Implement once; expose three ways.

**search**

- Input: `query` string, optional `limit` (default 8, max 50), optional
  `source_uri` filter.
- Hybrid: cosine kNN on `chunks.embedding` **and** `ts_rank_cd` on `chunks.tsv`
  (`plainto_tsquery('simple', query)`). Fuse with Reciprocal Rank Fusion.
- Output: `{ chunk_id, text, uri, heading_path, score }[]`

**fetch**

- Input: `chunk_id` or `uri`.
- Output: full chunk or document text plus `uri`, `heading_path`, `metadata`.

**list_sources**

- Output: `{ uri, kind, fetched_at, document_count }[]`

No `ingest` tool on MCP.

Write the generated project's [docs/rag-mcp.md](templates/docs-rag-mcp.md):
how a question is embedded (`query:`), hybrid search + RRF, fetch, list_sources,
and the three transports. Fill it when MCP/search exist.

## Transports

1. **stdio MCP** — default for Cursor/Claude: `<pkg> mcp` (stdio).
2. **Streamable HTTP MCP** — same tools at `/mcp`, FastAPI/Starlette mounted.
   Reject requests without `Authorization: Bearer $MCP_API_TOKEN`.
3. **REST** (OpenAPI): `GET /health` (no auth); `POST /search`, `GET /fetch`,
   `GET /sources` with bearer token. Webpage projects also get `POST /ingest`.

`GET /health` returns `{ "status": "ok" }` when the process is up. Do not
require DB for liveness; optional `GET /ready` may check Postgres.

## CLI

```text
<pkg> mcp              # stdio
<pkg> api              # uvicorn HTTP (MCP + REST)
<pkg> ingest           # bound source from env; no locator argument
<pkg> search "..."
<pkg> fetch <id-or-uri>
<pkg> sources
```

CLI search/fetch/sources talk to the database directly (no token). HTTP always
uses the token.

Progress logs go to **stderr** (crawl, delays, embed cache vs download, store,
search). JSON results stay on stdout. Default is verbose; `--quiet` hides INFO.
Never log tokens. MCP stdio keeps stdout clean.

## Auth

Constant-time compare of bearer token to `MCP_API_TOKEN`. Missing/wrong token:
401. Do not log the token.
