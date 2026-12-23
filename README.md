# Hi, I'm Azizbek Abdullayev

**AI & ML Engineer** in Tashkent, Uzbekistan — building strictly grounded multilingual RAG pipelines and multi-step tool-calling agents. I prioritize answer accuracy and verifiable grounding over sub-second speed or cheap shortcuts.

![Profile views](https://komarev.com)
![Python](https://shields.io)
![FastAPI](https://shields.io)
![Qdrant](https://shields.io)
![Docker](https://shields.io)
![AWS EC2](https://shields.io)

## Featured Project

### [Production-RAG-application](https://github.com/Azizbek-Abdulla/Production-RAG-application)
Trilingual (`UZ` / `RU` / `EN`) hybrid RAG and LangGraph agent running live on an AWS EC2 `t3.micro` (`1 GiB RAM`).

- **Live demo (4-query guest sandbox):** https://hybrid-rag.duckdns.org
- **Interactive API docs:** https://hybrid-rag.duckdns.org/docs
- **Retrieval & reranking:** OpenAI embeddings + Qdrant BM25 with Reciprocal Rank Fusion (RRF) + Cohere Rerank v3.5
- **Agent tool routing:** Intentionally small LangGraph graph with web search (Tavily / DuckDuckGo), a sandboxed AST calculator, and Notion sync — abstains with `"not found"` on out-of-scope queries instead of guessing
- **RAGAS evaluation (30 UZ/RU/EN questions in `eval/dataset.jsonl`):** `0.969` faithfulness · `0.953` context precision · `0.947` context recall (`7.02s` avg batch latency; `~8.8s` end-to-end live)

## Tech Stack

- **AI & Retrieval:** Python, LangGraph, RAG, Hybrid Search (Dense + BM25 / RRF), Qdrant, Cohere Rerank, RAGAS, PyTorch, Scikit-learn
- **Backend & Infra:** FastAPI, SQL, Docker, Linux, Nginx, AWS EC2, Git, GitHub Actions

## Contact

- **GitHub:** https://github.com/Azizbek-Abdulla
- **LinkedIn:** [linkedin](https://www.linkedin.com/in/azizbek-abdulla/)
- **Telegram:** [telegram](https://t.me/@azizbek_abdulla)
- **Languages:** Uzbek · English (C1 Advanced) · Russian
