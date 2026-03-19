# Architecture Deep-Dive

This page walks through every stage of the Production RAG Pipeline — from the initial user query to the final LLM-ready prompt with inline citations.

> **Navigation:** [Home](Home) · Architecture Deep-Dive · [How Perplexity Actually Searches the Internet](How-Perplexity-Actually-Searches-the-Internet)

---

## Pipeline Overview

```
User Query
  │
  ├─ Language Detection (Cyrillic ratio > 10% → Russian)
  │
  ├─ Dual Search (Bing + DuckDuckGo, parallel)
  │     └─ Results merged with position-based scoring
  │
  ├─ Semantic Pre-Filter
  │     └─ Cosine similarity: threshold 0.25 (RU) / 0.30 (EN)
  │     └─ ~11/20 results dropped before any HTTP fetch
  │
  ├─ Parallel Fetch (10 workers, 12s timeout)
  │
  ├─ Content Extraction & Quality Check
  │     └─ Structural + semantic validation
  │     └─ Boilerplate / ads / navigation stripped
  │
  ├─ Chunking (semantic topic-based, ~600 chars)
  │
  ├─ Hybrid Reranking
  │     └─ BM25 + Semantic similarity + Cross-encoder
  │     └─ MMR diversity control
  │     └─ Freshness penalties (news queries only)
  │
  └─ Context Building → LLM Prompt
        └─ Source deduplication & renumbering
        └─ Outdated source warnings
        └─ Clean citations [1], [2], [3]
```

---

## Stage 1: Language Detection

The pipeline auto-detects query language by counting the ratio of Cyrillic characters. If more than 10% of characters are Cyrillic, the query is classified as Russian; otherwise, English is assumed.

This affects two things downstream:

- **Embedding model selection**: Russian queries use `paraphrase-multilingual-MiniLM-L12-v2` (supports 13 languages); English queries use the faster `all-MiniLM-L6-v2`.
- **Search behavior**: DDG news mode activates on Russian news keywords (`новост`, `последн`) as well as English ones (`news`, `latest`).

Models download automatically on first run via `sentence-transformers`.

---

## Stage 2: Dual Search Engines

Both Bing and DuckDuckGo are queried in parallel. Results are merged using position-based scoring — higher-ranked results from each engine get more weight.

**Why two engines?**

- Bing tends to perform better for financial and factual queries.
- DuckDuckGo provides free, unrestricted access and has a dedicated News index.

**News detection:** When the pipeline detects news-related keywords in the query, DDG automatically switches to its News API endpoint. This returns actual news articles rather than generic homepages.

Each engine returns up to `num_per_engine` results (default: 10), giving ~20 raw results before filtering.

---

## Stage 3: Semantic Pre-Filtering

This is the key efficiency optimization. Before fetching any page, each search result is scored for relevance using embedding similarity.

**How it works:**

1. The query is encoded into an embedding vector.
2. Each result's `title + snippet` is also encoded.
3. Cosine similarity is computed between query and each result.
4. Results below the threshold are discarded.

**Thresholds:** 0.25 for Russian queries, 0.30 for English (Russian embeddings tend to produce lower similarity scores due to morphological complexity).

**Real-world impact:** In practice, roughly 11 out of 20 results get dropped at this stage. This saves approximately 6 seconds of fetch time and avoids processing irrelevant content entirely.

**Example:** For the query "LLM agents news":
- `flutrackers.com` (sim=0.12) → **filtered** (flu tracking site, not relevant)
- `llm-stats.com` (sim=0.68) → **fetched** (directly relevant)

---

## Stage 4: Parallel Fetch

Remaining URLs are fetched in parallel using up to 10 workers with a 12-second timeout per request. The HTTP client uses `curl-cffi` for better compatibility with modern websites (TLS fingerprinting, HTTP/2).

Failed fetches are silently excluded — no phantom sources appear in the final output.

---

## Stage 5: Content Extraction & Quality Check

Fetched HTML goes through a two-stage extraction process:

1. **Primary extraction** via `trafilatura` (if installed) — a specialized library for extracting article content from web pages.
2. **Fallback** to `BeautifulSoup` if trafilatura is not available or fails.

After extraction, content goes through quality validation:

### Context-Aware Content Detection

A two-stage check specifically designed for price lists and tables:

1. **Structural check:** Does more than 30% of lines look like numbers/prices?
2. **Semantic check:** Is this price-list content actually relevant to the query?

This means `cbr.ru` exchange rates **pass** for a "курс евро" query (sim=0.75) — because the tabular financial data is exactly what was asked for. But `steamcommunity.com` CS:GO marketplace prices get **rejected** (sim=0.05) — because game item prices aren't relevant to a currency exchange query.

No hardcoded domain whitelists are used. Everything is decided by semantic relevance.

### Content Cleaning

Boilerplate patterns are stripped: navigation menus, cookie banners, newsletter signup forms, ad blocks, and social media widgets. The goal is clean, article-like text.

---

## Stage 6: Chunking

Extracted content is split into chunks using semantic topic-based segmentation with a target size of approximately 600 characters per chunk.

Unlike naive fixed-size chunking, this approach tries to keep semantically coherent passages together — a paragraph about one topic won't be split in the middle.

---

## Stage 7: Hybrid Reranking

This is the most sophisticated stage. Chunks are scored using multiple signals:

### BM25 (Lexical)
Classic term-frequency scoring. Works well for exact keyword matches and doesn't require any ML models. This is the fallback when semantic models aren't installed.

### Semantic Similarity
Each chunk is compared to the query using the same embedding model from Stage 3. This captures meaning even when exact words don't match.

### Cross-Encoder (Optional)
A more powerful but slower relevance model that looks at query-chunk pairs together (not independently). Provides the highest quality ranking but requires the `semantic` extras to be installed.

### MMR Diversity Control
Maximal Marginal Relevance ensures the top chunks aren't all saying the same thing. It balances relevance with diversity — so the LLM gets a broader view of the topic rather than five chunks from the same source.

### Freshness Penalties

Activated only for news-type queries (auto-detected via keyword patterns):

| Content Age | Penalty |
|-------------|---------|
| > 30 days   | −2 to confidence score |
| > 7 days    | −1 to confidence score |
| ≤ 7 days    | No penalty |

Non-news queries (prices, how-to guides, reference material) are unaffected by freshness penalties.

### Adaptive Weighting

The relative weight of BM25 vs. semantic vs. cross-encoder scoring adapts based on query type. Factual queries lean more on lexical matching; open-ended queries weight semantic similarity higher.

---

## Stage 8: Context Building & Prompt Assembly

The final stage turns ranked chunks into a clean LLM prompt:

1. **Ghost filtering** — any references to sources that were dropped during reranking are removed.
2. **Source renumbering** — citations are renumbered sequentially [1], [2], [3] so there are no gaps.
3. **Outdated warnings** — sources flagged as stale in Stage 7 get an explicit age warning in the prompt.
4. **Date injection** — current date and time are injected into the prompt so the LLM can reason correctly about time-sensitive information.
5. **Citation sync** — every `[N]` reference in the text maps to an actual source URL at the bottom.

The result is a self-contained prompt that any LLM can use to produce a cited, well-structured answer.

---

## Graceful Degradation

The pipeline is designed to work at multiple capability levels:

| Installed Extras | Behavior |
|-----------------|----------|
| Base only | Lexical (BM25) ranking, BeautifulSoup extraction |
| `.[extraction]` | Adds trafilatura for better content extraction |
| `.[semantic]` | Adds embedding-based pre-filtering, semantic reranking, cross-encoder |
| `.[full]` | All of the above |

Each stage checks for available dependencies at runtime and falls back gracefully. You never get an import error — just a simpler pipeline.

---

## Module Map

| Module | Responsibility |
|--------|---------------|
| `production_rag_pipeline.search` | Bing/DDG search, result merging, language filtering |
| `production_rag_pipeline.fetch` | HTTP client, retries, parallel page fetching |
| `production_rag_pipeline.extract` | Content extraction, publish-date parsing, chunking, quality filtering |
| `production_rag_pipeline.rerank` | BM25, semantic relevance, answer-span detection, MMR, cross-encoder |
| `production_rag_pipeline.pipeline` | End-to-end orchestration: search → fetch → extract → rerank → context |
| `production_rag_pipeline.prompts` | Final LLM prompt assembly |
| `production_rag_pipeline.core` | Internal runtime settings and optional dependency state |

---

## Configuration

All pipeline parameters can be tuned via `RAGConfig`:

```python
from production_rag_pipeline import RAGConfig, build_llm_prompt

config = RAGConfig(
    num_per_engine=12,      # results per search engine
    top_n_fetch=8,          # max pages to fetch
    fetch_timeout=10,       # seconds per request
    total_context_chunks=12 # chunks in final prompt
)

prompt = build_llm_prompt("latest AI news", config=config)
```

Configuration can also come from YAML files or environment variables with the `RAG_` prefix:

```bash
export RAG_TOP_N_FETCH=8
export RAG_FETCH_TIMEOUT=10
production-rag-pipeline "latest AI news" --config config.example.yaml
```

---

*← Back to [Home](Home) · Next: [How Perplexity Actually Searches the Internet](How-Perplexity-Actually-Searches-the-Internet) →*