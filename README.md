# Enterprise RAG Platform

An enterprise Retrieval-Augmented Generation (RAG) platform featuring a Python 3.11 backend, a Next.js frontend, configurable vector stores (FAISS / Qdrant), cross-encoder reranking, multi-provider LLM routing with guardrails, an automated evaluation harness, and agent workflow support.

---

## Tech Stack & Capabilities

- **Backend & Storage**: Python 3.11, PostgreSQL (`asyncpg` + Alembic migrations), Redis (job queue and query caching)
- **Vector Stores**: FAISS (local index) or Qdrant (`QDRANT_HOST`, `QDRANT_PORT`, `QDRANT_COLLECTION`)
- **Embeddings & Reranking**:
  - Embeddings: `BAAI/bge-small-en-v1.5`
  - Reranker: `BAAI/bge-reranker-base`
  - Configurable chunking (`CHUNK_SIZE=600`, `CHUNK_OVERLAP=100`), top-k retrieval (`RETRIEVAL_TOP_K=20`), rerank top-k (`RERANK_TOP_K=5`), and similarity threshold (`SIMILARITY_THRESHOLD=0.45`)
- **LLM Providers**:
  - OpenRouter (comma-separated model fallback list), OpenAI, Google Gemini, Anthropic, Ollama, Gensara Labs, and `extractive` mode for deterministic evaluation
  - Configurable fallback (`LLM_FALLBACK_ENABLED`)
- **Guardrails & Safety**:
  - PII redaction (`PII_REDACTION_ENABLED`)
  - Grounding checks (`GROUNDING_CHECK_ENABLED`)
  - Refusal threshold (`REFUSAL_THRESHOLD=0.50`)
  - JWT authentication (`HS256`, configurable access/refresh token expiry)
- **Observability**: Prometheus metrics (`ENABLE_PROMETHEUS`) and Langfuse tracing (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`)
- **Frontend**: Next.js (Node.js 22) with NextAuth (`NEXTAUTH_SECRET`)
- **Agent Workflows**: Optional Tavily web search integration (`TAVILY_API_KEY`) and user-built agent workflows (`data/agents/`)

---

## Repository Structure

```text
.
├── .github/workflows/
│   └── ci.yml              # CI pipeline (backend tests, evaluation harness, frontend build)
├── alembic/                # Database migrations
├── data/                   # Local data, indices, models, eval reports, and agent workflows
├── deploy/                 # Deployment configurations
├── docs/                   # Documentation and generated evaluation reports
├── frontend/               # Next.js web application
├── scripts/                # Utility scripts (e.g., reindex.py, run_eval.py)
├── src/                    # Backend source code (agents, api, core, db, evaluation, generation, retrieval, workers)
├── tests/                  # Unit and integration tests
├── ui/                     # UI assets and screenshots
├── .dockerignore
├── .env.example            # Environment variable template
└── .gitignore
```

---

## Configuration

Copy `.env.example` to `.env` and fill in your secrets and provider keys:

```bash
cp .env.example .env
```

Key environment variable groups defined in [`.env.example`](.env.example):

| Group | Key Variables |
| :--- | :--- |
| **Application & API** | `ENVIRONMENT`, `DEBUG`, `LOG_LEVEL`, `API_HOST`, `API_PORT`, `API_WORKERS`, `CORS_ORIGINS` |
| **Authentication** | `JWT_SECRET_KEY`, `JWT_ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS`, `DEV_MODE` |
| **Database & Cache** | `DATABASE_URL`, `DATABASE_URL_SYNC`, `REDIS_URL`, `QUERY_CACHE_ENABLED`, `QUERY_CACHE_TTL_SECONDS` |
| **Vector Store** | `VECTOR_STORE_TYPE` (`faiss` or `qdrant`), `VECTOR_STORE_PATH`, `QDRANT_HOST`, `QDRANT_PORT`, `QDRANT_COLLECTION` |
| **Retrieval & Reranking** | `EMBEDDING_MODEL_NAME`, `RERANKER_MODEL_NAME`, `CHUNK_SIZE`, `CHUNK_OVERLAP`, `RETRIEVAL_TOP_K`, `RERANK_TOP_K`, `SIMILARITY_THRESHOLD` |
| **LLM Providers** | `LLM_PROVIDER`, `LLM_MODEL`, `LLM_TEMPERATURE`, `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `ANTHROPIC_API_KEY`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `GENSARA_API_KEY` |
| **Guardrails** | `PII_REDACTION_ENABLED`, `GROUNDING_CHECK_ENABLED`, `REFUSAL_THRESHOLD`, `STALENESS_WINDOW_DAYS` |
| **Observability** | `ENABLE_PROMETHEUS`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST` |
| **Frontend & Docker** | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `PUBLIC_URL`, `NEXTAUTH_SECRET` |
| **Agent Search** | `TAVILY_API_KEY` |

> [!IMPORTANT]
> Never commit `.env` or real API keys. Keep `DEV_MODE=false` in production environments.

---

## CI/CD Pipeline

The GitHub Actions workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pushes and pull requests to `main`, `master`, and `develop`:

1. **Backend Tests (`backend`)**
   - Installs CPU PyTorch and project dependencies with `uv` (`pip install uv`, `uv pip install --system -e ".[dev]"`).
   - Lints with `ruff check src tests scripts --select E9,F63,F7,F82`.
   - Runs `pytest tests -q`.
2. **Evaluation Harness (`evaluation`, runs on `push` after `backend`)**
   - Runs `python scripts/reindex.py` and `python scripts/run_eval.py` with `LLM_PROVIDER=extractive` and `LLM_FALLBACK_ENABLED=false`.
   - Uploads `data/eval/eval_report.json` and `docs/evaluation_report.md` as the `evaluation-report` artifact.
3. **Frontend Build (`frontend`)**
   - Uses Node.js 22 in `frontend/`.
   - Runs `npm ci`, `npm run typecheck`, and `npm run build`.
