# File Guide

A quick pointer to where things live, for whenever I forget six months from now. Pairs with BUILD_SUMMARY.md, which covers the overall architecture.

## Backend entry points

`backend/app/main.py` wires up the FastAPI app and includes all the routers. Routes are split by feature in `backend/app/api/`: `auth.py`, `documents.py`, `queries.py`, `admin.py`. Each route file is thin and just calls into `backend/app/services/`, where the actual logic lives.

## The agent pipeline

`backend/app/agents/` has one file per agent (`retrieval_agent.py`, `contextualization_agent.py`, `answer_generation_agent.py`, `validation_agent.py`) plus `orchestrator.py`, which runs them in sequence and is what `queries.py` calls.

## RAG and data

`backend/app/rag/` handles document parsing and chunking (`loader.py`, `chunker.py`), embeddings (`embeddings.py`), and querying Chromadb (`retriever.py`). `backend/app/models/` has the SQLAlchemy models, `backend/app/schemas/` has the Pydantic request and response shapes, and `backend/app/core/` has config, the DB session, and JWT and password handling.

## Frontend

`frontend/src/pages/` has one file per screen (Login, Register, Chat, Admin, NotFound). `frontend/src/components/` has the shared pieces: navbar, chat message rendering, route guards, document upload. `frontend/src/store/` has the Zustand stores (auth, chat, documents), and `frontend/src/services/api.js` is the single Axios client everything else imports.

## Docs and config

`docs/` has setup, architecture, deployment, and troubleshooting notes. `docker-compose.yml` and the two Dockerfiles (backend, frontend) define the containers, and `.env.example` lists the environment variables you need to set.

## Adding a new feature

Route in `api/`, logic in `services/`, model in `models/` if it touches the DB, schema in `schemas/` for the request and response shape. On the frontend: a new page in `pages/` if it is a new screen, otherwise a component in `components/`, plus a store update in `store/` if it needs shared state.
