# Ingest and chunking

## Bound source (always)

Every project is bound to **one** source at scaffold time. The interview
locator is written to `.env` / `.env.example`. Ingest reads that env. Do **not**
put a URL, path, dump file, or other locator on the CLI or in the HTTP body.

| Source type | Env locator | Notes |
| --- | --- | --- |
| webpage | `INGEST_START_URL` | HTML caps: `INGEST_MAX_PAGES`, `INGEST_MAX_DEPTH`. JSON APIs: `INGEST_API_ENABLED`, `INGEST_API_BASE`, `INGEST_API_LOCALE`, `INGEST_API_PER_PAGE` (max_pages does **not** cap API pages) |
| files | `INGEST_SOURCE_PATH` | Directory or file |
| dump | `INGEST_SOURCE_PATH` | SQL / CSV / JSON dump path |
| other | `INGEST_SOURCE_PATH` (or one extra env named in README) | Still env-only, never CLI |

Also set `INGEST_SOURCE_KIND` to `webpage` \| `files` \| `dump` \| `other`.

## CLI (always)

```text
<pkg> ingest
<pkg> ingest [--max-pages N] [--max-depth N]
```

No positional locator. Optional flags are crawl caps only (webpage); they
override env, they do not choose a source.

Idempotent: upsert by URI + content hash.

Pipeline: fetch bound source → extract text/structure → hash → skip if
unchanged → chunk → embed with `passage: ` prefix → upsert documents/chunks →
delete chunks that disappeared from this URI.

Log each of those steps to stderr ([logging.md](logging.md)). A crawl must
not be silent.

Write the generated project's [docs/ingestion.md](templates/docs-ingestion.md)
from this pipeline (flowchart + env locator + skip/embed/domain steps). Do not
leave the template placeholders after ingest works.

## HTTP ingest (webpage source only)

`POST /ingest` JSON `{ "max_pages?", "max_depth?" }` (body optional). Same
pipeline as CLI; URL comes from `INGEST_START_URL`. Requires
`Authorization: Bearer $MCP_API_TOKEN`. Not an MCP tool.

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
- **JSON APIs (required when the UI is an SPA).** If listing pages have almost
  no `<a href>` and load rows over XHR, discover those endpoints (JS
  `baseURL` / `/api/...`, Network tab). Ingest **all pages** of each
  collection (`meta.last_page`). Do **not** apply `INGEST_MAX_PAGES` to API
  pagination. Send locale cookies/headers if names are otherwise `null`.
  Upsert domain tables **and** RAG documents (`kind=api`, stable URI per
  record). Same polite delay between API calls. Disable with
  `INGEST_API_ENABLED=false`. Document endpoints in `docs/ingestion.md`.

## Other sources

Files: walk `INGEST_SOURCE_PATH`; support `.md`, `.txt`, `.html`, `.pdf`
(pypdf) unless the user named a narrower set. Recurse unless told not to.

Dumps: read `INGEST_SOURCE_PATH` (file or directory of dump files). Parse the
format named in the interview; still upsert by URI + content hash.

Other: use the env locator written at setup. Do not add a CLI locator later.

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
