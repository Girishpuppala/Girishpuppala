<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=Girish%20Kumar%20Puppala&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=AI%2FML%20Engineer%20%C2%B7%20AI%20Agents%20%C2%B7%20RAG%20%C2%B7%20MLOps%20on%20AWS&descSize=17&descAlignY=58" alt="Girish Kumar Puppala, AI/ML Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/Girishpuppala">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3200&pause=900&color=2C9C8F&center=true&vCenter=true&width=600&lines=Building+AI+agents+that+do+the+work;Building+RAG+systems+that+cite+sources;Hybrid+search%3A+BM25+%2B+vectors+%2B+RRF;LLM+evaluation%2C+guardrails+%26+tracing;MLOps+on+AWS+SageMaker" alt="Typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/girishkumar9010/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://www.credly.com/badges/979637ec-7289-4db9-ac78-f3ad893c827b/public_url"><img src="https://img.shields.io/badge/AWS-Certified%20Solutions%20Architect-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS Certified Solutions Architect – Associate"/></a>
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/GirishKumarPuppala-7711/EE564109CBF12CCB?sharingId=804D5B5FBF98B725"><img src="https://img.shields.io/badge/GitHub-Certified%20Agentic%20AI%20Developer-8250DF?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Certified: Agentic AI Developer"/></a>
  <img src="https://img.shields.io/badge/Open%20to-AI%2FML%20Roles-2ea44f?style=for-the-badge" alt="Open to AI/ML roles"/>
</p>

---

## 👋 About Me

I'm an **AI/ML Engineer** with **3+ years** of experience shipping machine learning and Generative AI systems in **financial services** and **healthcare**. I focus on the part of AI that has to work every day: retrieval that finds the right passage, answers that cite their sources, **agents that use tools safely and ask before they act**, pipelines that run on schedule, and metrics that prove it.

```python
class Girish:
    role        = "AI/ML Engineer @ J.P. Morgan Chase"
    location    = "Ohio, USA"
    focus       = ["AI Agents", "RAG", "Hybrid Search", "LLM Evaluation", "MLOps"]
    stack       = ["Python", "Go", "Claude API", "LlamaIndex", "Qdrant", "FastAPI", "AWS SageMaker", "PySpark"]
    education   = "MS Computer Science, University of Dayton (2025)"
    certified   = ["AWS Certified Solutions Architect – Associate",
                   "GitHub Certified: Agentic AI Developer"]
    learning    = ["Agent frameworks (LangGraph)", "LLM evaluation at scale"]
    open_to     = "AI/ML Engineering roles and collaborations"
```

---

## 📈 Impact at a Glance

<div align="center">

| 🎯 Retrieval Hit Rate@10 | ⚡ p95 Latency | 💸 LLM Prompt Size | 🏥 Patient-Risk F1 | 🚀 Feature Pipeline Runtime |
| :---: | :---: | :---: | :---: | :---: |
| **71% → 94%** | **4.2s → 2.3s** | **−32%** | **0.88** | **42% faster** |
| Hybrid BM25 + BGE-large | Async I/O + Redis + HNSW | Metadata filters + dedup | XGBoost, class weighting | PySpark on AWS EMR |

</div>

---

## 💼 Experience

### 🏦 AI/ML Engineer · **J.P. Morgan Chase** · Ohio · *Mar 2025 – Present*
- Built **hybrid retrieval** (BM25 + BGE-large embeddings) for financial terms, tickers and exact-match queries, lifting **Hit Rate@10 from 71% to 94%**.
- Built an **Unstructured + OCR ingestion pipeline** that turns financial PDFs, including their tables, into structured chunks for retrieval.
- Cut **p95 retrieval latency from 4.2s to 2.3s** with async I/O, Redis caching and **Qdrant HNSW** indexing.
- Reduced average **LLM prompt size by ~32%** with LlamaIndex metadata filters, context trimming and duplicate removal.
- Added **NVIDIA NeMo Guardrails** against prompt injection and jailbreak attempts, plus **Arize Phoenix** tracing for retrieval and generation.

### 🏥 ML Engineer · **Medvora Healthcare** · India · *May 2021 – Apr 2023*
- Built **PySpark + AWS EMR** pipelines for clinical and patient data, making daily feature processing **42% faster**.
- Trained **XGBoost** patient-risk models on imbalanced data, reaching **F1 0.88**.
- Built time-based feature pipelines with point-in-time handling to avoid training-data leakage.
- Automated training and batch inference over millions of records with **SageMaker Pipelines + GitLab CI/CD**.
- Introduced **MLflow** tracking and versioning, plus **CloudWatch** monitoring for data quality and drift.

---

## 🚀 Featured Projects

<table>
<tr>
<td colspan="3" width="50%" valign="top">

### 🤖 [Job Copilot](https://github.com/Girishpuppala/job-copilot)
**An AI agent for job hunting that does the work, not just answers questions**

Paste a job post and it checks the role (visa, level, years), scores your resume requirement by requirement, **tailors it inside your own PDF** without inventing anything, drafts outreach and tracks the application. It asks before it changes anything.

**▶ [Try the live demo](https://job-copilot-ten-kappa.vercel.app)** · **118 tests + 4 eval suites** in CI · **$0.004** per full run on Haiku

- **Hand-written agent loop**, no framework: streaming tool calls over the Claude API, 8 tools, step and tool-call budgets
- **Human in the loop**: tracker changes and outreach drafts pause for Approve / Reject
- **Honest tailoring**: code checks reject rewrites that invent skills, numbers or employers; a PDF comes back as the same PDF with only the rewritten lines changed
- **Built for untrusted input**: hidden-text stripping, prompt-injection detection, SSRF-safe fetching, a prompt-leak canary and no send tool
- **Evals that found real bugs**: on 20 hand-labelled job posts the parser read 96% of fields right on its first run (85% on unseen real posts); each miss became a regression test

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
<td colspan="3" width="50%" valign="top">

### 📚 [DocuMind](https://github.com/Girishpuppala/documind)
**Cited Q&A over the 2,840-page USCIS Policy Manual**

Ask a question in plain English and get an answer with **chapter, section and page citations**, or an honest "I don't know."

**▶ [Try the live demo](https://documind-ui-fp79.onrender.com)** · **98% correct** on a 40-question eval · **1.6¢** per answer

- Hybrid search: **BM25-weighted Postgres full-text search + pgvector**, fused with **Reciprocal Rank Fusion**, plus LLM query rewriting
- **Self-check**: a second model verifies every sentence against the sources (false alarms tuned from 79% to 10%)
- **Agentic fallbacks**: when the manual doesn't cover a question, Claude runs its own web searches limited to official .gov sites (with a search budget); an **auto-router** answers with a free Groq model first and escalates to Claude only when the self-check fails
- **Tool calling**: a hand-written tool loop (calculator, date) with one adapter for Claude and one for OpenAI-compatible APIs; the calculator parses expressions safely instead of using `eval()`
- **LLM-as-judge evals in GitHub Actions** that caught a silent bug costing 20 points and showed reranking *hurt* accuracy (90% vs 98%)
- **Langfuse** tracing, private uploads, an OPT dates calculator, **85 tests**; live on Render + Neon

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" width="33%" valign="top">

### 🔀 [llm-gateway](https://github.com/Girishpuppala/llm-gateway)
**One API for OpenAI, Claude and local Ollama models**

A single FastAPI chat endpoint that lets any app switch between cloud and local LLMs by changing one field.

- One request and response format across **three providers**, hiding their differences in system prompts, token limits, temperature and streaming formats
- **SSE streaming** that waits for the first token, so a bad key or model returns a real 401/404 instead of a broken stream
- Unified error handling and optional **API-key auth**
- Runs with **Docker Compose**; **14 tests** in GitHub Actions with providers mocked

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
<td colspan="2" width="33%" valign="top">

### 🗄️ [blobstore](https://github.com/Girishpuppala/blobstore)
**Content-addressed storage in Go, built for AI pipelines**

Every file is stored once, named by its hash. Identical uploads are free and downloads can be cached forever.

- **Streams** uploads while computing every digest: ~9 KB of memory per 1 MiB uploaded
- **Hard links** give one file many digest names; no copies
- **Lock-free races**: the filesystem's atomic `link()` decides which of 64 simultaneous identical uploads wins
- **Embedding cache** for RAG: unchanged chunks are never re-embedded
- 20 tests with Go's race detector; benchmarks show SHA-256 at 1.1 GB/s

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
<td colspan="2" width="33%" valign="top">

### 🔌 [goswitch](https://github.com/Girishpuppala/goswitch)
**A concurrent Ethernet switch in Go, built to study systems under load**

MAC learning, flooding, aging and per-port bounded queues at simulated line rates, with channels and no mutexes.

- **Isolation**: a port overloaded 10x drops 90%, while a neighboring 90 Mbit/s flow loses **0 frames**
- **Buffer sizing**: burst drops fall from 64% to 0% as the queue grows from 4 to 128 frames
- Tests caught **head-of-line blocking** and a pacing bug that delivered 6.1 of 10 Mbit/s
- ~580,000 frames/s on 2 cores; 16 tests with the race detector

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Concurrency](https://img.shields.io/badge/Concurrency-channels-334155?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
</tr>
</table>

<details>
<summary><b>🤖 How Job Copilot's agent works (click to expand)</b></summary>
<br/>

```mermaid
flowchart LR
    U[Job post] --> M{Claude picks<br/>the next tool}
    M -->|read| R[read_job_post +<br/>record_job_details]
    M -->|score| S[score_resume<br/>hybrid retrieval]
    M -->|rewrite| T[tailor_resume<br/>honesty checks]
    M -->|act| A{Approve?}
    A -->|yes| W[track_application /<br/>save_outreach_draft]
    A -->|no| M
    R --> M
    S --> M
    T --> M
    W --> M
    M -->|done| F[Score, gaps +<br/>tailored PDF]
```

</details>

<details>
<summary><b>🔍 How DocuMind answers a question (click to expand)</b></summary>
<br/>

```mermaid
flowchart LR
    Q[User question] --> N[Normalize + LLM rewrite]
    N --> K[BM25-weighted<br/>full-text search]
    N --> V[pgvector<br/>semantic search]
    K --> F[Reciprocal Rank Fusion]
    V --> F
    F --> L[LLM answer<br/>from top pages]
    L --> C[Self-check:<br/>every sentence vs sources]
    C --> A[Answer + section/page citations]
```

</details>

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,go,java,js,fastapi,nextjs,docker,aws,postgres,mysql,redis,sklearn,git,github,gitlab,linux,bash,vscode&perline=9" alt="Tech stack icons"/>
</p>

<table align="center">
<tr><td><b>🤖 GenAI & LLMs</b></td><td>
<img src="https://img.shields.io/badge/AI%20Agents-7C3AED?style=flat-square" alt="AI Agents"/>
<img src="https://img.shields.io/badge/Tool%20Calling-5B21B6?style=flat-square" alt="Tool Calling"/>
<img src="https://img.shields.io/badge/MCP-111827?style=flat-square" alt="Model Context Protocol (MCP)"/>
<img src="https://img.shields.io/badge/Human--in--the--loop-4C1D95?style=flat-square" alt="Human-in-the-loop"/>
<img src="https://img.shields.io/badge/RAG-0F766E?style=flat-square" alt="RAG"/>
<img src="https://img.shields.io/badge/LlamaIndex-6E40C9?style=flat-square" alt="LlamaIndex"/>
<img src="https://img.shields.io/badge/NeMo%20Guardrails-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NeMo Guardrails"/>
<img src="https://img.shields.io/badge/Ragas-334155?style=flat-square" alt="Ragas"/>
<img src="https://img.shields.io/badge/Unstructured-1F2937?style=flat-square" alt="Unstructured"/>
<img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API"/>
<img src="https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"/>
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq"/>
<img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square" alt="Langfuse"/>
</td></tr>
<tr><td><b>🔎 Search & Data</b></td><td>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" alt="Qdrant"/>
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="PySpark"/>
<img src="https://img.shields.io/badge/AWS%20EMR-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS EMR"/>
<img src="https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black" alt="Hadoop"/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" alt="SQL"/>
</td></tr>
<tr><td><b>📊 Machine Learning</b></td><td>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
<img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square" alt="XGBoost"/>
<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square" alt="LightGBM"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
</td></tr>
<tr><td><b>⚙️ MLOps & Cloud</b></td><td>
<img src="https://img.shields.io/badge/AWS%20SageMaker-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS SageMaker"/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"/>
<img src="https://img.shields.io/badge/Arize%20Phoenix-4B5563?style=flat-square" alt="Arize Phoenix"/>
<img src="https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white" alt="CloudWatch"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/GitLab%20CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI/CD"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</td></tr>
<tr><td><b>🧩 Apps & APIs</b></td><td>
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</td></tr>
</table>

---

## 🏅 Certifications & Education

<table>
<tr>
<td align="center" width="160">
  <a href="https://www.credly.com/badges/979637ec-7289-4db9-ac78-f3ad893c827b/public_url">
    <img src="https://images.credly.com/size/680x680/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="110" alt="AWS Certified Solutions Architect – Associate"/>
  </a>
</td>
<td>
  <b>AWS Certified Solutions Architect – Associate</b><br/>
  Designing secure, scalable and cost-efficient systems on AWS.<br/>
  <a href="https://www.credly.com/badges/979637ec-7289-4db9-ac78-f3ad893c827b/public_url">Verify on Credly →</a>
</td>
</tr>
<tr>
<td align="center" width="160">
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/GirishKumarPuppala-7711/EE564109CBF12CCB?sharingId=804D5B5FBF98B725">
    <img src="https://skillicons.dev/icons?i=github" width="96" alt="GitHub Certified: Agentic AI Developer"/>
  </a>
</td>
<td>
  <b>GitHub Certified: Agentic AI Developer (GH-600)</b> · <i>Dec 2026</i><br/>
  Designing, building and evaluating AI agents: tool use and MCP, memory and state, multi-agent coordination and guardrails.<br/>
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/GirishKumarPuppala-7711/EE564109CBF12CCB?sharingId=804D5B5FBF98B725">Verify on Microsoft Learn →</a>
</td>
</tr>
</table>

🎓 <b>Master's in Computer Science</b>, University of Dayton, USA · <i>May 2025</i>

---

## 🌱 Right Now

- 🤖 Shipped **[Job Copilot](https://job-copilot-ten-kappa.vercel.app)**: an AI agent that scores and tailors resumes against job posts, with human approval, honesty checks and evals in CI
- 🚀 Shipped **[DocuMind](https://documind-ui-fp79.onrender.com)**: live, cited Q&A over the USCIS Policy Manual, 98% on its eval set, with a self-check and a free-model-first route
- 🔌 Built an **MCP server** for Claude Desktop and a no-framework tool-calling loop to learn agents from first principles
- ⚙️ Built **[blobstore](https://github.com/Girishpuppala/blobstore)** and **[goswitch](https://github.com/Girishpuppala/goswitch)** in Go to go deeper on storage and concurrency
- 🧠 Next: rebuilding Job Copilot's agent loop in **LangGraph** to compare it with the hand-written one, and **LLM evaluation at scale**
- 💬 Ask me about **AI agents, RAG, hybrid search, LLM evaluation, Go concurrency, or MLOps on AWS**

---

## 🤝 Let's Connect

I'm open to **AI/ML Engineering roles** and happy to collaborate on AI agents, RAG, evaluation and MLOps projects.
If you're hiring or building something interesting, **[message me on LinkedIn](https://www.linkedin.com/in/girishkumar9010/)**.

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Girishpuppala&label=Profile%20views&color=2C5364&style=flat-square" alt="Profile views"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=110&section=footer" alt="" width="100%"/>
</p>
