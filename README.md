# Local RAG with Ollama + Postgres/pgvector + Mastra

This project implements a **Retrieval-Augmented Generation (RAG)** system that runs entirely **locally**, using:

- **Ollama** for:
  - Local chat model: `gpt-oss` (or any tools-capable model)
  - Local embedding model (e.g., `all-minilm`, `embeddinggemma`, etc.) :contentReference[oaicite:9]{index=9}
- **PostgreSQL + pgvector** as the vector database
- **Mastra** as the TypeScript agent framework
- **Ollama AI provider for AI SDK** to connect Ollama models into Mastra agents :contentReference[oaicite:10]{index=10}

---

## Prerequisites

1. **Node.js** ≥ 18 (with global `fetch`)
2. **Docker** & **Docker Compose**
3. **Ollama** installed and running locally :contentReference[oaicite:11]{index=11}

   ```bash
   # Start Ollama (if not already running)
   ollama serve
