# MCP calls and RAG questions

`search`, `fetch`, and `list_sources` are one implementation, three surfaces:
MCP (stdio + HTTP `/mcp`), REST, CLI. Ingest is not an MCP tool.

## Search

```mermaid
sequenceDiagram
  participant User
  participant API as MCP or CLI or REST
  participant Embed as Embedder
  participant PG as Postgres

  User->>API: search(query, limit?, source_uri?)
  API->>Embed: "query: " + question
  API->>PG: vector kNN + FTS simple
  API->>API: Reciprocal Rank Fusion
  API-->>User: text, uri, heading_path, score
```

Document: prefix `query: `, hybrid cosine + `simple` FTS, RRF (`k=60`), no
reranker, citation fields, bearer token on HTTP MCP/REST, stderr logs, stdout
JSON / MCP framing.

## fetch / list_sources

fetch: chunk UUID or document URI. list_sources: uri, kind, fetched_at,
document_count.

## Agent loop

search → citations → optional fetch. Do not ingest via MCP.
