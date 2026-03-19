# Production RAG Pipeline — Wiki

**Free Perplexity-style web search for local sLLM**

A Python library that gives any local LLM free access to web search — like Perplexity, but self-hosted and without API costs or limits. Searches Bing + DuckDuckGo, filters noise before fetching, extracts clean content, reranks by relevance, and outputs a complete LLM-ready prompt with inline citations.

---

## 📖 Wiki Pages

| Page | Description |
|------|-------------|
| **[Home](Home)** | You are here — project overview and navigation |
| **[Architecture Deep-Dive](Architecture-Deep-Dive)** | Detailed walkthrough of every pipeline stage: search, filtering, extraction, reranking, and prompt assembly |
| **[How Perplexity Actually Searches the Internet](How-Perplexity-Actually-Searches-the-Internet)** | Research article analyzing Perplexity's search architecture and how this project compares |

---

## 🚀 Quick Start

```python
from production_rag_pipeline import build_llm_prompt

prompt = build_llm_prompt("latest AI news", lang="en")
print(prompt)
```

```bash
# CLI
production-rag-pipeline "latest AI news"
production-rag-pipeline "Bitcoin price" --mode search
production-rag-pipeline "новости ИИ" --mode read --lang ru
```

---

## 📦 Installation

```bash
git clone https://github.com/KazKozDev/production_rag_pipeline.git
cd production_rag_pipeline
pip install .          # base
pip install .[full]    # all optional dependencies
```

---

## 🔗 Links

- 📂 [GitHub Repository](https://github.com/KazKozDev/production_rag_pipeline)
- 📋 [README](https://github.com/KazKozDev/production_rag_pipeline#readme)
- 🐛 [Issues](https://github.com/KazKozDev/production_rag_pipeline/issues)
- 🏷️ [Releases](https://github.com/KazKozDev/production_rag_pipeline/releases)
- 📄 [MIT License](https://github.com/KazKozDev/production_rag_pipeline/blob/main/LICENSE)
- 👤 [Artem KK on LinkedIn](https://www.linkedin.com/in/kazkozdev/)