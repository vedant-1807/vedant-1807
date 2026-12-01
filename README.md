<h1 align="center">Hey!!!! I'm Vedant 👋</h1>

<p align="center">
  <b>AI Engineer</b> building LLM agents, RAG systems and the evals that prove they work.<br>
  MS Applied Data Science @ USC · San Francisco · Open to AI Engineer and Forward Deployed Engineer roles
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vedantbhenia/"><img src="https://img.shields.io/badge/LinkedIn-vedantbhenia-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:vbhenia@gmail.com"><img src="https://img.shields.io/badge/Email-vbhenia%40gmail.com-EA4335?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://vedant-portfolio-delta.vercel.app"><img src="https://img.shields.io/badge/Portfolio-visit-111111?logo=vercel&logoColor=white" alt="Portfolio"></a>
</p>

---

### What I work on

- **Agents that are safe to give real power.** The model reads and explains; deterministic code makes the decisions that move money or touch data.
- **Retrieval that holds up.** Hybrid search, reranking, permission-aware RAG, and citations you can check.
- **Evals first.** Every project ships with a test suite, an eval harness and a results table, so "it works" is a number, not a vibe.

---

### Featured projects

#### 🛒 [Returns Desk](https://github.com/vedant-1807/returns-desk): multi-tenant AI returns and exchanges desk
An AI agent reads a shopper's message and explains the outcome, deterministic Python services decide eligibility and are the only code that can move money, and a supervisor handles exceptions.
- Permission-aware RAG on Postgres row-level security + pgvector, an MCP tool server, and a model gateway with routing, budgets and failover across free models
- **287 tests** against real Postgres, 16 acceptance tests, signed payment webhooks and Stripe test mode
- Eval harness with an LLM judge calibrated against hand labels: **0 incorrect financial actions** across 300 generated cases
- `LangGraph` `FastAPI` `PostgreSQL` `pgvector` `MCP` `Next.js` `Docker`
<!-- Add after deploy:  **[Live demo](URL) · [2-min walkthrough](URL)** -->

#### 🔀 [MergeAgent](https://github.com/vedant-1807/ai-merge-conflict-resolver): AI merge-conflict resolution that proves its fix
A GitHub App where a team of agents (triage → analyzer → resolver → verifier) resolves PR merge conflicts, and only opens a draft PR once the project's own tests pass in a sandbox.
- Least-privilege MCP tools per agent, cost-aware model routing with per-job budgets, hardened Docker sandbox
- Benchmark on **100 real historical merges** from Flask, Click, Werkzeug, Jinja and pytest: deterministic triage alone resolves **28.1%** of 231 conflict hunks with zero LLM calls
- `LangGraph` `MCP` `FastAPI` `Redis` `pgvector` `Docker`

#### 💬 [SoulSync](https://github.com/vedant-1807/soulsync): multi-agent mental-health companion · [live demo](https://soulsync-hqjz.vercel.app/)
A supervisor routes each message to CBT, mood-tracking, crisis-detection or resource agents, grounded in a vetted knowledge base.
- Hybrid BM25 + semantic retrieval with cross-encoder reranking; two-stage crisis detection
- LLM-as-judge evals for safety, routing and groundedness
- `LangGraph` `ChromaDB` `Groq` `FastAPI` `Next.js`

---

### Open source

- ✅ **Merged:** [haystack-core-integrations #4315](https://github.com/deepset-ai/haystack-core-integrations/pull/4315): fixed a crash in Ollama streaming tool calls when an agent calls a tool with no arguments; added sync and async tests from a real local stream
- 🔍 **In review:** [Observra #138](https://github.com/open-agent-ai-security/observra/pull/138), [#135](https://github.com/open-agent-ai-security/observra/pull/135): a LlamaIndex tracing adapter for agent runs, and a fix for multi-agent handoffs being split into two sessions

---

### Experience

- **Briza** · Data Science & AI Intern: RAG policy assistant with hybrid retrieval and cross-encoder reranking on self-hosted open models; cut hallucination rate from **22% to 9%** on a 2K-question eval set
- **App Sphere** · Data Science Intern: YOLOv8 pest detection on 20K field images, **0.89 mAP@0.5**
- **Publication** · IEEE: brain tumor detection with Faster R-CNN on BraTS 2020

---

### Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/MCP-000000?logo=anthropic&logoColor=white" alt="MCP">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?logo=langchain&logoColor=white" alt="LangSmith">
  <img src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white" alt="GCP">
</p>

<p align="center"><i>Currently: deploying Returns Desk and contributing to open-source agent tooling (tracing, evals, RAG).</i></p>
