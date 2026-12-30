# GitSavvy

**An AI assistant that understands GitHub repositories.** GitSavvy ingests a repository, splits the code into meaningful chunks with Tree-sitter, embeds them into a vector database, generates documentation from the bottom up (function → class → file → module), and answers questions about the code through a grounded RAG chatbot.

Built with **FastAPI**, **PostgreSQL + pgvector**, **Celery + Redis**, and open-source models from Hugging Face (**BAAI/bge-code-v1** for embeddings, **Qwen2.5-Coder-3B-Instruct** for generation), all running in Docker with a GPU worker.

---

## What it does

| Capability | How it works |
|---|---|
| **Repository ingestion** | Adds a GitHub repo, clones it, filters out irrelevant files, and syncs metadata, issues and comments. |
| **Code-aware chunking** | Splits source files by syntax (functions, classes) using Tree-sitter across many languages, with token-window fallback for plain text. |
| **Semantic search** | Embeds each chunk with `bge-code-v1` and stores vectors in PostgreSQL with **pgvector**. |
| **Documentation generation** | Writes docs bottom-up: functions first, then summaries for classes, files and modules built from the lower levels. |
| **RAG chatbot** | Retrieves the most relevant chunks by vector similarity, builds a grounded prompt, and streams the answer over a **WebSocket**. The prompt tells the model not to invent files, functions or behaviour. |
| **Contributor features** | GitHub sign-in via Firebase, repository recommendations from user embeddings, "good first issue" browsing, issue claiming, badges and a personal work dashboard. |

---

## Architecture

```mermaid
flowchart LR
    Client[Web / mobile client] -->|REST + WebSocket| API[FastAPI app]
    API --> DB[(PostgreSQL + pgvector)]
    API -->|enqueue tasks| Redis[(Redis broker)]
    Redis --> Worker[Celery GPU worker]
    Worker -->|clone + parse| Repo[Repository files]
    Worker -->|Tree-sitter chunks| Embed[bge-code-v1 embeddings]
    Embed --> DB
    Worker -->|prompts| LLM[Qwen2.5-Coder-3B-Instruct]
    LLM -->|docs| DB
    LLM -->|streamed tokens via Redis pub/sub| API
    Flower[Flower dashboard] --> Redis
```

**Why this design:** model inference is slow and needs a GPU, so it runs in a separate Celery worker. The API stays fast, queues the heavy work, and relays chatbot tokens back to the client through Redis pub/sub as they are generated.

### Chatbot flow (RAG)

1. The user asks a question about a repository over the WebSocket.
2. The question is embedded with the same model used for the code.
3. pgvector returns the nearest code chunks (L2 distance).
4. A grounded prompt is built from those chunks and the question.
5. Qwen2.5-Coder generates the answer, streamed token by token back to the client.

---

## Tech stack

- **API:** Python 3.12, FastAPI, Pydantic, WebSockets
- **Data:** PostgreSQL 17, pgvector, SQLAlchemy, Alembic migrations
- **Async jobs:** Celery, Redis, Flower
- **AI/ML:** Hugging Face Transformers, BAAI/bge-code-v1, Qwen/Qwen2.5-Coder-3B-Instruct, Tree-sitter
- **Auth:** Firebase Authentication with GitHub
- **DevOps:** Docker, Docker Compose, NVIDIA GPU container support

---

## Project structure

```
src/
├── main.py                  # FastAPI app and router registration
├── worker.py                # Celery worker
├── config.py                # Settings from environment variables
├── core/
│   ├── embedder.py          # Embedding model loading and inference
│   └── llm.py               # LLM loading and generation
└── features/
    ├── authentication/      # Firebase + GitHub sign-in
    ├── repositories/        # Add repos, stats, recommendations
    ├── indexer/             # Tree-sitter chunking + embeddings
    ├── documentation_generator/  # Bottom-up docs
    ├── chatbot/             # RAG over WebSocket
    ├── issues/              # Issue and comment sync
    ├── contributions/       # Claim issues
    ├── badges/  profileInfo/  userWork/
alembic/                     # Database migrations
docker/                      # API, GPU worker and Flower images
postgres/                    # pgvector extension + optional DB restore
```

---

## Getting started

### Prerequisites

- Docker and Docker Compose
- An NVIDIA GPU with the NVIDIA Container Toolkit (for the model worker)
- A Firebase project with GitHub sign-in enabled
- A Hugging Face token

### 1. Configure environment

Create a `.env` file in the project root:

```env
DB_USERNAME=gitsavvy
DB_PASSWORD=change-me
DB_NAME=gitsavvy_db
DB_HOST=db
DB_PORT=5432

CELERY_BROKER_URL=redis://redis:6379
CELERY_RESULT_BACKEND=redis://redis:6379

HF_TOKEN=your-hugging-face-token
EMBEDDING_MODEL_NAME=BAAI/bge-code-v1
LLM_MODEL_NAME=Qwen/Qwen2.5-Coder-3B-Instruct
```

Place your Firebase service account key at `src/serviceAccountKey.json`. Never commit this file.

### 2. Start the stack

```bash
docker compose up -d --build
```

| Service | URL |
|---|---|
| API docs (Swagger) | http://localhost:8000/docs |
| Flower (task monitor) | http://localhost:5555 |
| PostgreSQL | localhost:5432 |

### 3. Run migrations

```bash
docker exec -it gitsavvy_fastapi alembic upgrade head
```

The models are downloaded into `.hf/` the first time the GPU worker uses them.

---

## Main API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/github/sync` | Sign in and sync the GitHub user |
| `POST` | `/repositories/add-repo` | Add and index a repository |
| `GET` | `/repositories/recommend` | Recommended repositories for the user |
| `GET` | `/repositories/{repo_id}/stats` | Repository statistics |
| `GET` | `/documentation/{repo_id}/children` | Browse generated docs |
| `GET` | `/issues/{repo_id}` | List repository issues |
| `POST` | `/contributions/issues/{issue_id}/claim` | Claim an issue |
| `WS` | `/chatbot/ws` | Ask questions about a repository |

Full, interactive documentation is available at `/docs` once the API is running.

---

## Roadmap

- Automated tests and a CI pipeline with GitHub Actions
- Publish the model-evaluation scripts and results
- Configurable model providers (local or hosted)
