# AI Tutor

A full-stack app I built to explore retrieval-augmented generation (RAG) and multi-agent orchestration for answering student questions over uploaded course documents.

## Stack

Backend: FastAPI, SQLAlchemy + PostgreSQL, LangChain, Chromadb (vector store), JWT auth. Frontend: React 18 (JSX) + Vite, Tailwind CSS, Zustand for state. Infra: Docker / docker-compose, Nginx in front for production.

## How a question gets answered

The frontend sends the question to `/api/queries/ask`, which runs it through four agents in sequence: a `RetrievalAgent` that pulls the top-k relevant chunks from Chromadb, a `ContextualizationAgent` that organizes them into a coherent context, an `AnswerGenerationAgent` that calls the LLM to draft an answer, and a `ValidationAgent` that checks the answer against the source chunks and attaches a confidence score. The response, with sources and score, goes back to the frontend and is logged to Postgres for query history and admin stats.

## Layout

```
backend/app/
  api/          auth, documents, queries, admin routes
  agents/       the four-agent orchestrator described above
  rag/          document loading (PDF/DOCX/TXT), chunking, embedding, retrieval
  services/     business logic between the API layer and the DB
  models/       SQLAlchemy models (users, documents, chunks, queries)
  schemas/      Pydantic request/response schemas
  core/         config, DB session, JWT/password hashing

frontend/src/
  pages/        Login, Register, Chat, Admin dashboard
  components/   Navbar, chat message rendering, route guards, document upload
  store/        Zustand stores (auth, chat, documents)
  services/     Axios API client

docs/           setup, architecture, deployment and troubleshooting notes
```

## Running it locally

Backend:
```
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your OPENAI_API_KEY
python init_db.py
uvicorn app.main:app --reload
```

Frontend:
```
cd frontend
npm install && npm run dev
```

Frontend runs on :3000, API on :8000 (Swagger docs at /docs). `init_db.py` seeds an admin and a student demo account — check that script for the actual credentials rather than hardcoding them here.

## Current state

Auth (JWT, admin/student roles), document upload, and the chat flow are functional end to end. There's a WebSocket route for real-time chat (`/api/queries/ws/{client_id}`) but the chat UI currently talks to the REST `ask` endpoint instead — the WebSocket isn't wired into the frontend yet. No automated test suite yet either; testing so far has been manual.
