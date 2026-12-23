# <p align="center">Hi 👋, I'm Azizbek Abdullayev</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Azizbek-Abdulla&label=Profile+Views&style=for-the-badge&color=0e75b6"/>
  <img src="https://img.shields.io/github/followers/Azizbek-Abdulla?style=for-the-badge"/>
  <img src="https://img.shields.io/github/stars/Azizbek-Abdulla?affiliations=OWNER&style=for-the-badge"/>
</p>

---

# 👨‍💻 About Me

I'm **Azizbek Abdullayev**, an **AI & Machine Learning Engineer** based in Tashkent, Uzbekistan, focused on strictly grounded multilingual **RAG** pipelines and multi-step tool-calling **AI Agents**.

I prioritize answer accuracy and verifiable grounding over sub-second speed or cheap shortcuts, especially when underlying data changes daily.

I studied **E-Commerce (Digital Economy)** at Tashkent State University of Economics and build end-to-end systems from retrieval evaluation to live Linux deployment.

---

## 🚀 What I Do

- 🔍 Build trilingual (`UZ` / `RU` / `EN`) hybrid RAG pipelines (dense + BM25 / RRF)
- 🤖 Design multi-step tool-calling AI agents with LangGraph and LangChain
- ⚡ Ship FastAPI backends and Streamlit UIs deployed on AWS EC2, Docker, and Nginx
- 📊 Evaluate retrieval and grounding quality with RAGAS benchmarks
- 🛡️ Enforce strict abstention (`"not found"`) on out-of-scope queries
- ☁️ Run production stacks inside tight memory limits (`1 GiB RAM`)

---

# 🏆 Highlights

- 🧠 AI & ML Engineer in Tashkent, Uzbekistan
- 🎓 E-Commerce (Digital Economy), Tashkent State University of Economics
- 🌐 Live demo deployed at `hybrid-rag.duckdns.org`
- 📊 `0.969` RAGAS faithfulness across 30 `UZ` / `RU` / `EN` questions
- 🗣️ Uzbek · English (C1 Advanced) · Russian
- 🚀 Aiming to build deep tech & AI infrastructure products

---

# 🌱 Currently Exploring

- RAGAS evaluation pipelines
- Langfuse observability & tracing
- MLflow experiment tracking
- Cross-lingual & low-resource (`UZ`) lexical retrieval
- Agentic tool routing & reliability
- AI Infrastructure & System Design

---

# 🛠 Tech Stack

## Languages & Core ML

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn"/>
</p>

---

## Backend, UI & Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=fastapi,postgres,aws,docker,nginx,linux"/>
</p>

<p>
  <img src="https://shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white"/>
</p>

---

## AI / Retrieval / Agent Tools

<p>
  <img src="https://shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://shields.io/badge/Qdrant-DC244C?style=for-the-badge"/>
  <img src="https://shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"/>
  <img src="https://shields.io/badge/Cohere_Rerank-39594D?style=for-the-badge"/>
  <img src="https://shields.io/badge/RAGAS-0E75B6?style=for-the-badge"/>
  <img src="https://shields.io/badge/Tavily-0F172A?style=for-the-badge"/>
  <img src="https://shields.io/badge/Notion_Sync-000000?style=for-the-badge&logo=notion&logoColor=white"/>
</p>

---

# ⚙️ Tools

<p>
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,vscode,postman,apple"/>
</p>

---

# 📊 GitHub Analytics

<img src="https://herokuapp.com" alt="GitHub Streak" />

---

## 🚀 Featured Project Breakdown

<table>
<tr>
<td width="50%">

### 🔍 Hybrid Multilingual RAG

Trilingual (`UZ` / `RU` / `EN`) retrieval combining OpenAI embeddings with Qdrant BM25 via Reciprocal Rank Fusion (RRF) and Cohere Rerank v3.5.

**Tech Stack**

- Python
- Qdrant
- BM25 / RRF
- Cohere Rerank v3.5

</td>

<td width="50%">

### 🤖 LangGraph Tool Agent

Intentionally compact tool-calling graph that abstains with `"not found"` instead of guessing on out-of-scope questions.

**Tech Stack**

- LangGraph
- Tavily / DuckDuckGo
- Sandboxed AST Calculator
- Notion Sync

</td>
</tr>

<tr>
<td width="50%">

### 📊 RAGAS Evaluation Suite

Benchmarked on 30 `UZ` / `RU` / `EN` questions (`eval/dataset.jsonl`): `0.969` faithfulness, `0.953` context precision, `0.947` context recall.

**Metrics**

- `7.02s` avg batch latency
- `~8.8s` end-to-end live latency
- Accuracy prioritized over speed

</td>

<td width="50%">

### ☁️ Constrained Live Deployment

4-query guest sandbox running on an AWS EC2 `t3.micro` (`1 GiB RAM`) behind Nginx and HTTPS.

**Endpoints**

- `https://hybrid-rag/duckdns.org`
- `https://duckdns.org`
- Docker & GitHub Actions CI

</td>
</tr>
</table>

---

# 📂 Repository

| Repository | Description |
|------------|-------------|
| 🤖 [Production-RAG-application](https://github.com/Azizbek-Abdulla/Production-RAG-application) | Trilingual (`UZ` / `RU` / `EN`) hybrid RAG & LangGraph agent on AWS EC2 |

---

# 🎯 Focus & Goals

- 🎯 Ship strictly grounded, verifiable AI systems on changing real-world data
- 📊 Expand evaluation & observability with RAGAS, Langfuse, and MLflow
- 🌍 Improve low-resource (`UZ`) retrieval quality
- 🚀 Build toward deep tech and AI infrastructure

---

# 📈 Engineering Principle

> Accuracy beats speed and cheap shortcuts.

If a cached or retrieved match is borderline, verify against the source and call the LLM rather than serving a confident guess.

---

# 🤝 Let's Connect

<p align="center">
  <a href="https://linkedin.com/in/Azizbek-Abdulla">
    <img src="https://shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/Azizbek-Abdulla">
    <img src="https://shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://hybrid-rag.duckdns.org">
    <img src="https://shields.io/badge/Live_Demo-0E75B6?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  </a>
  <a href="https://t.me/Azizbek-Abdulla">
    <img src="https://shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/>
  </a>
</p>

---

<p align="center">

### ⭐ Thanks for visiting my profile!

If you find `Production-RAG-application` useful, consider giving it a ⭐ and following along.

<img src="https://hybrid-rag.duckdns.org"/>

</p>
