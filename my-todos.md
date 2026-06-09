# CapAnalyse Implementation Checklist

This checklist outlines the logical steps to implement the CapAnalyse architecture end-to-end. Tasks are sequenced to establish database, backend auth, and frontend wireframes first, followed by ingestion, retrieval, and live RAG integration.

---

## 🛠️ Phase 1: Environment & Dependency Setup
- [ ] **1.1 Backend Dependency Installation**
  - Run `uv sync` in `backend/` to initialize environment.
  - Install dependencies: `fastapi`, `uvicorn`, `pydantic`, `pydantic-settings`, `httpx`, `structlog`, `openai`, `supabase`, `pydantic-ai`, `sqlalchemy`, `alembic`, `psycopg[binary]`, `pgvector`.
  - Install dev dependencies: `pytest`, `ruff`.
- [ ] **1.2 Frontend Scaffolding**
  - Initialize React SPA in `frontend/` using `pnpm create vite . --template react-ts`.
  - Install dependencies: `react-router-dom`, `@supabase/supabase-js`, `lucide-react`.
  - Install dev dependencies: `tailwindcss`, `@tailwindcss/vite`, `typescript`.
- [ ] **1.3 Environment Configuration Setup**
  - Create `backend/app/config.py` using `Pydantic` settings to validate variables from `backend/.env`.
  - Create `frontend/src/lib/env.ts` to validate variables from `frontend/.env`.

---

## 🗄️ Phase 2: Database Models & Schema Migrations
- [ ] **2.1 SQLAlchemy Model Declarations**
  - Create `backend/app/database/models.py`.
  - Define schemas for `profiles`, `chat_threads`, `chat_messages`, `source_documents`, `document_chunks`, and `message_citations`.
- [ ] **2.2 Alembic Initialization & Migration Setup**
  - Run `uv run alembic init alembic` from `backend/`.
  - Configure `alembic/env.py` to import models from `app/database/models.py` and retrieve connection string from `app.config.settings`.
- [ ] **2.3 First Migration Application**
  - Generate migration: `uv run alembic revision --autogenerate -m "initial_schema"`.
  - Review migration to ensure custom Postgres features are handled (e.g., `create extension vector`, HNSW, GIN indices, generated TSVector).
  - Apply migration with `uv run alembic upgrade head`.

---

## 🔒 Phase 3: Supabase Authentication
- [ ] **3.1 Frontend Auth Forms**
  - Install shadcn/ui components (`card`, `button`, `input`, `label`).
  - Create a `/login` page with email authentication via `@supabase/supabase-js`.
  - Implement router guarding in `App.tsx` (redirect unauthenticated users to `/login`).
- [ ] **3.2 Backend Authorization Dependency**
  - Create `backend/app/auth/dependencies.py`.
  - Implement a `get_current_user` FastAPI dependency checking `Authorization: Bearer <JWT>` against Supabase Auth.

---

## 💬 Phase 4: Basic Chat Loop (Mock Stream)
- [ ] **4.1 Frontend API Client**
  - Create `frontend/src/lib/http.ts` wrapping native `fetch` to auto-inject the active Supabase Auth token.
  - Create `frontend/src/lib/api.ts` wrapping endpoints for loading threads, creating threads, and fetching histories.
- [ ] **4.2 Stubbed FastAPI Chat Stream**
  - Create `POST /chat/stream` in `backend/app/api/chat.py`.
  - Emit simulated token-by-token text streams in the format expected by the Vercel AI SDK.
- [ ] **4.3 Chat Layout Interface**
  - Add Vite tailwind directives in `frontend/src/index.css`.
  - Install shadcn UI components (`scroll-area`, `textarea`, `sheet`, `avatar`).
  - Implement thread sidebar and scrolling chat panel using the Vercel AI SDK's React hooks linked to `/chat/stream`.

---

## 📥 Phase 5: Ingestion Pipeline & Search
- [ ] **5.1 Ingestion Parser**
  - Implement parsing of downloaded filings from `data/downloads/` into Markdown-like clean text.
  - Set up a chunking utility using token-length bounds with overlapping context.
  - Generate embeddings for each chunk via OpenAI's embedding API.
  - Write parsed documents and chunks to database.
- [ ] **5.2 Retrieval Layer**
  - Create semantic search queries against `document_chunks` using `pgvector` Cosine Similarity.
  - Create keyword search queries using Postgres full-text search.
  - Implement Reciprocal Rank Fusion (RRF) in Python to merge semantic and keyword results.

---

## 🤖 Phase 6: PydanticAI Agent & Grounding
- [ ] **6.1 PydanticAI Agent Setup**
  - Create `backend/app/assistant/agent.py`.
  - Register retrieval tools: `search_filings` and `read_chunk`.
  - Define the system prompt enforcing grounding (refuse to answer if not in context, list source citations, omit investment advice).
- [ ] **6.2 Citation & Grounding Validator**
  - Implement `backend/app/grounding/validator.py` to post-validate that all LLM-selected citations match text within the retrieved chunks.
- [ ] **6.3 Live RAG Wiring**
  - Update `POST /chat/stream` to invoke the PydanticAI agent, process citations, and stream actual content.

---

## 🎨 Phase 7: UI/UX Polishing
- [ ] **7.1 Source Citations UI**
  - Render citation links inline with message content (e.g., `[1]`, `[2]`).
  - Display interactive slide-out panel or tooltip showing the raw filing source excerpt, page/section number, and company information.
- [ ] **7.2 Error Handling & Empty States**
  - Display clear UI states for grounding failures, rate-limits, and search timeouts.
  - Implement clean empty states with suggestion starter questions from the client brief.
