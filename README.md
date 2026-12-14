# Kumud Sharma
**AI Engineer · Agentic systems, LLM applications and production automation**

[![GitHub](https://img.shields.io/badge/GitHub-winterbeer-181717?style=flat&logo=github)](https://github.com/winterbeer)

---

## About Me

I design and ship AI systems that run inside real business operations: agents that read messy operational data, question the people behind it, remember the answers and report to management, all without anyone babysitting them.

My focus is the hard part of applied AI: making LLM output **trustworthy enough to act on**. I separate what the model is good at (reading, judging, asking, planning) from what code must guarantee (facts, permissions, limits), and I build the guardrails, memory and evaluation that let an agent run unattended.

- **Agent architecture:** ReAct and multi-agent designs (router, parallel specialists, critic and refinement loops), tool use, MCP servers, scheduled and event-driven agents
- **Reliability by design:** validation layers that reject unsupported model output, append-only audit logs, model fallback chains, token-budget control, eval harnesses with LLM-as-judge
- **Production stack:** Python, TypeScript, FastAPI, LangGraph, Cloudflare Workers / Durable Objects / D1, Postgres, offline-first PWAs
- **Retrieval and ML:** RAG pipelines, embeddings and vector stores, local LLMs, classic ML for prediction and NLP

---

## Experience

### AI & Automation Executive | *(Current)*
Leading AI and automation in an industrial B2B organisation, taking systems from idea to daily production use across branches and departments.

- **Service follow-up agent (in production):** designed and built an autonomous agent that audits branch service reports against CRM data, interviews coordinators by text or voice in Hindi and English, and delivers a weekly management report with one confirmed status per ticket. The model can only save a fact if it is backed by an exact quote, which keeps hallucinated facts out of memory. ([public version](https://github.com/winterbeer/service-agent))
- **Parts Desk (in production):** built the company's spare-parts claim and order system, an event-sourced, offline-first PWA that replaced email threads between branches, the spares team and suppliers. ([public version](https://github.com/winterbeer/parts-desk))
- **Company Brain:** architecting an internal knowledge and intelligence layer that centralises business context and supports decision-making, covering data-source integration, retrieval and reasoning.
- **Workflow automation:** n8n and low-code pipelines, including industry-intelligence agents that fetch, filter and deliver domain-relevant market news, and automations that cut manual reporting and communication work.

---

## Latest Work
*Most recently updated first.*

### 🛠️ Service Follow-up Agent · `TypeScript` `Cloudflare` `MCP` `Claude` · *Latest*
An autonomous agent that keeps field-service tickets moving. Every day it reads a branch's service sheet, cross-checks it against CRM exports, asks the coordinator short targeted questions (typed or by voice, Hinglish-friendly), remembers every answer per ticket, and sends management a weekly report with a colour-coded close date for each ticket.

- **"Claude proposes, code decides":** a Cloudflare Worker is the only path into memory, and it rejects any update that isn't backed by an exact quote from the coordinator's own answer
- One SQLite **Durable Object per branch** keeps each branch's data strictly separate; answers are bound to tickets by question ID, not by AI matching
- Hand-written **stateless MCP server (28 tools)** driven by Claude scheduled tasks, with no API key; Whisper speech-to-text; runs entirely on Cloudflare's free plan
- Agent behaviour is defined as goals and judgement in a Claude skill, not a rigid checklist; 48 unit tests plus end-to-end checks covering branch isolation and rejection of invented quotes

[View Repository →](https://github.com/winterbeer/service-agent)

---

### 📦 Parts Desk · `JavaScript` `Cloudflare Workers` `D1` `PWA`
An offline-first claim and order tracker for spare parts, with no framework and no build step. Branches raise claims, the spares team sources, quotes, orders and dispatches, and one chat per ticket replaces the email threads.

- **Event sourcing:** nothing is overwritten; every ticket's state is computed from an append-only log, giving a full audit timeline
- **One rules file, two runtimes:** the same `core.js` validates actions offline in the browser and acts as the final check on the server
- **Offline sync:** IndexedDB outbox, batched sync with cursors, photo upload retries, Web Push alerts
- Role and branch scoping (sensitive supplier data never reaches branches); about 30 test suites cover the business rules

[View Repository →](https://github.com/winterbeer/parts-desk)

---

### 📋 FollowUp Copilot · `Python` `LangGraph` `FastAPI` `Postgres`
An agentic accountability assistant that cross-checks field sales reps' daily CRM activity and asks the specific follow-up question a manager would ask, for every lead, every day.

- LangGraph ReAct agent with a **Postgres-backed checkpointer**; memory across days resurfaces unresolved leads and tracks "tomorrow" commitments
- **Rolling structured session summary** (about 200 tokens at any length) instead of raw history, which solved token-limit failures by lead 10–15 without losing pattern detection across the session
- **Model fallback chain** (Groq Qwen3-32B, then GLM-4.5-Flash) so rate limits never crash a session; optional Claude for narrative summaries and an **LLM-judge eval layer**
- Structured management digest on a daily schedule, behaviour traces feeding an eval harness

[View Repository →](https://github.com/winterbeer/crm-followup-agent)

---

### 🎯 Ideal Customer Profile Generator · `n8n` `Groq` `Multi-agent`
A seven-agent system that turns a plain-English product description into an Ideal Customer Profile, built to make its own decisions, grade its own output and correct itself.

- A **Router** classifies the input and writes adaptive instructions for four **parallel specialists** (Demographic, Behavioral, Psychological, Problem/JTBD)
- A **Synthesizer** merges their analyses; a **Critic** scores consistency, specificity, completeness and actionability
- Profiles that fail the critic are rewritten by a **Refinement agent** using the critic's feedback; the output is a downloadable HTML report

[View Repository →](https://github.com/winterbeer/Ideal-Customer-Profile)

---

### 🤱 Sakhi: Maternal Care Assistant · `Python` `LangChain` `RAG` `Ollama`
An AI maternal-health assistant offering accessible health guidance, symptom awareness and nutrition advice.

- Modular design: Streamlit frontend, FastAPI backend, separate symptom-checker and nutrition-advisor modules
- RAG pipeline over a curated maternal-health knowledge base using ChromaDB and Sentence Transformers
- Runs on a **local LLM via Ollama**, so health conversations stay private

[View Repository →](https://github.com/winterbeer/Sakhi--Maternal-Care-Assistant)

---

### Earlier ML work
- **🎬 Movie Recommendation System:** content-based recommender using NLTK text processing and similarity modelling. [Repository →](https://github.com/winterbeer/movie_recommendation_system)
- **🦠 Disease Outbreak Prediction:** ML model that surfaces early-warning signals from historical and epidemiological data. [Repository →](https://github.com/winterbeer/Prediction_Of_Disease_Outbreaks)

---

## Skills

**Languages:** Python, TypeScript, JavaScript, SQL  
**Agents & LLMs:** LangGraph, LangChain, MCP, Claude, Groq (Llama, Qwen), Ollama, prompt engineering, multi-agent orchestration, LLM-as-judge evaluation  
**Retrieval & ML:** RAG, embeddings, ChromaDB, Sentence Transformers, Scikit-learn, NLTK, Whisper speech-to-text  
**Backend & Infra:** FastAPI, Node.js / Express, Cloudflare Workers, Durable Objects, D1, Postgres, SQLite, APScheduler  
**Frontend:** Streamlit, offline-first PWAs (IndexedDB, service workers, Web Push)  
**Automation:** n8n, REST APIs, scheduled and event-driven agents  
**Practices:** event sourcing, validation layers for model output, audit logging, unit and end-to-end testing, free-tier cost engineering

---

## Current Focus

Making agents dependable enough to run a business process on their own: **better evaluation of agent behaviour**, **memory that stays correct over weeks**, and **human-in-the-loop designs** where the AI does the legwork and people only confirm what matters.

---

*Building agents that people actually rely on.*
