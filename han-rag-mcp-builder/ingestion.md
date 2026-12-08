# Ingest and chunking

## CLI (always)

```text
<pkg> ingest <locator> [--max-pages N] [--max-depth N]
```

Locator is a URL or filesystem path. Idempotent: upsert by URI + content hash.

Pipeline: fetch → extract text/structure → hash → skip if unchanged → chunk →
embed with `passage: ` prefix → upsert documents/chunks → delete chunks that
disappeared from this URI.

## HTTP ingest (webpage source only)

`POST /ingest` JSON `{ "url", "max_pages?", "max_depth?" }`. Same pipeline as
CLI. Requires `Authorization: Bearer $MCP_API_TOKEN`. Not an MCP tool.

## Webpage crawl

- Same host as the start URL only.
- Honor `robots.txt` (`User-agent: *` and the project user-agent).
- Cap `max_pages` and `max_depth` (interview defaults 50 and 2).
- **One in-flight HTTP request per host.** Do not prefetch in parallel.
- **Between requests**, `await` a random delay uniformly in **5–15 seconds**
  (`INGEST_DELAY_MIN_SECONDS` / `INGEST_DELAY_MAX_SECONDS`, defaults 5 and 15).
  First request may start immediately. Do not use a fixed 0.5s delay.
- Strip nav/footer/boilerplate when possible.
- Store canonical URL as `uri`.

## Other sources

Files: walk a directory; support `.md`, `.txt`, `.html`, `.pdf` (pypdf) unless
the user named a narrower set. Recurse unless told not to.

## Armenian-aware chunking

Do **not** use English NLTK/spaCy sentencizers as-is. Do **not** split on ASCII
`.` (abbreviations in Armenian). Do **not** size chunks with tiktoken.

1. Split the document on headings (HTML `h1–h6` or markdown `#`). Keep
   `heading_path` like `Section > Subsection`.
2. Inside a heading block, split sentences on U+0589 `։`, and also `!` / `?`
   when they are sentence-final. Treat ASCII `.` as not sentence-final.
3. Pack sentences into chunks targeting 300–400 tokens of the **ATE-2
   tokenizer**, max 512. Overlap 10–15% of the previous chunk (by tokens).
4. If a heading block is small, merge with the next sibling under the same
   parent until the target size.

Question mark in Armenian is often infix `՞` on a word, not terminator.

## Embeddings

```python
model = SentenceTransformer("Metric-AI/armenian-text-embeddings-2-large")
# passages:
emb = model.encode("passage: " + chunk_text, normalize_embeddings=True)
# queries (retrieval):
q = model.encode("query: " + question, normalize_embeddings=True)
```

Override model name with `EMBEDDING_MODEL` in `.env`. If dim ≠ 1024, the
migration for `vector(N)` must match — new Alembic revision, never hand-edit.

Store embeddings as `vector(1024)`. Cosine distance.
