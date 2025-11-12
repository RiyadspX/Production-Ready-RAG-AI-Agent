# 🧠 Production-Grade RAG AI App (Python + Qdrant + Inngest)

A production-ready **Retrieval-Augmented Generation (RAG)** system built in Python, inspired by Tech With Tim’s “Production-Grade RAG AI App” project.

This repository demonstrates how to move from a simple prototype to a **robust, monitored, and deployable AI application** with observability, retry logic, and event-driven orchestration.

---

## 🚀 Overview

This project shows how to integrate:

- 🧩 **FastAPI** → for serving RAG endpoints and exposing the API.
- 🧠 **Qdrant** → as a high-performance vector database to store and retrieve embeddings.
- ⚙️ **Inngest** → for event-driven background jobs (retry, throttling, rate-limiting).
- 🔍 **OpenAI / HuggingFace embeddings** → for semantic search.
- 🐳 **Docker** → for reproducible local and cloud deployment.
- 🧾 **Structured logging & observability** → to track performance and failures.

It is designed to emulate a **real-world production RAG pipeline**, not just a demo.

---

## 📚 Key Concepts Learned

### 🧠 RAG (Retrieval-Augmented Generation)
How to build an AI system that:
1. Embeds documents into vectors.
2. Stores them in a vector database (Qdrant).
3. Retrieves relevant context for each query.
4. Augments an LLM prompt with the context for more accurate answers.

### ⚙️ Inngest for Production Workflow
Learned how to use **Inngest** to:
- Handle background tasks (embedding, ingestion, and query processing).
- Manage retries and rate limits automatically.
- Add **observability and event logs** without custom code.

### 🧱 Dockerization
Containerized the app with:
- **Dockerfile** → to package Python dependencies and API.
- **docker-compose.yml** → to run the API + Qdrant together locally.

### 🧩 Observability & Logging
- Added structured logs for every API request and event.
- Implemented error handling, retries, and timeouts.
- Used async tasks to avoid blocking inference calls.

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|-------|-------------|----------|
| Backend | **FastAPI** | REST API for RAG |
| Vector DB | **Qdrant** | Store & query embeddings |
| Event Orchestration | **Inngest** | Background jobs, retries |
| Embeddings | **OpenAI / HuggingFace** | Semantic vectorization |
| Containerization | **Docker** | Deployment & isolation |
| Logging | **Structlog / Loguru** | Observability & debugging |

---

## 🧑‍💻 How to Run Locally

### 1️⃣ Start Qdrant
```bash
docker run -d --name qdrantdb -p 6333:6333 -v "${PWD}/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

### 2️⃣ Install dependencies
```bash
uv venv
uv pip install -e .
```

### 3️⃣ Run the FastAPI app
```bash
uv uvicorn app.main:app --reload
```

### 4️⃣ Start Inngest Dev server (optional)
```bash
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

Then open the Inngest dashboard at http://127.0.0.1:8288