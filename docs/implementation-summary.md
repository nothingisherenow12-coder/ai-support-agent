# Implementation summary

## Portfolio-ready project description

> I designed and assembled an AI-assisted support operations workspace that combines a React and TypeScript frontend with a FastAPI and PostgreSQL backend. I integrated PDF ingestion and pgvector retrieval for source-cited answers, structured customer and ticket tools, CSV import, role-based access, chat history, audit events, and an approval-gated ticket action workflow. I added Docker-based local development, Alembic migrations, backup and restore scripts, and GitHub Actions checks. I used AI coding assistance during parts of development and reviewed the resulting code and behavior.

Use this as a draft, not as a claim that every line was personally authored. Keep the parts that accurately reflect your contribution, and be ready to explain the relevant code and tradeoffs.

## Areas to be ready to explain

| Area | Relevant implementation |
|---|---|
| Frontend and API integration | `frontend/src/pages/`, `frontend/src/api/`, React Router, Axios session handling, `VITE_API_BASE_URL` |
| Authentication and permissions | `backend/app/core/security.py`, `backend/app/routers/auth.py`, `backend/app/routers/users.py` |
| Customer and ticket data | SQLAlchemy models, schemas, API routers, paginated listing and CSV import routes |
| Document question answering | `backend/app/services/parser.py`, `chunker.py`, `ingestion.py`, `embedding.py`, `retrieval.py`, `rag.py` |
| AI routing | `backend/app/services/intent_classifier.py`, `tool_selector.py`, `orchestrator.py`, `ai_client.py` |
| Human-approved writes | `backend/app/services/action_planner.py`, `action_service.py`, `action_executor.py` |
| Database operations | `backend/alembic/versions/`, `backend/scripts/`, `docker-compose.yml` |
| Verification and delivery | `backend/tests/`, `frontend/package.json`, `.github/workflows/ci.yml` |

## Verified in the current workspace

- Frontend typecheck and production build: `cd frontend && npm run build` — passed on 27 November 2026.
- Backend database-independent checks: from `backend`, run `python -m pytest -q tests/test_security.py tests/test_ai_client.py tests/test_chunker.py tests/test_intent_classifier.py tests/test_parser.py` — 19 passed, 1 skipped on 27 November 2026.
- Hosted frontend: the Vercel deployment loaded and displayed the sign-in page on 27 November 2026. This confirms reachability only; it does not verify a logged-in workflow or backend health.
- Full database integration suite: not verified in this workspace because Docker Desktop/PostgreSQL was unavailable.

## Interview walkthrough

Be prepared to draw and explain one request from browser to database. A useful example is an action request:

1. The UI sends an authenticated message to `POST /api/v1/chat`.
2. The backend classifies intent and validates a proposed action.
3. The proposal is persisted with a reviewable status; no ticket is created yet.
4. A permitted user approves it.
5. The executor revalidates the record, locks the action, and commits the ticket plus executed status transactionally.

For the RAG example, explain how PDF text becomes chunks and Gemini embeddings, how pgvector retrieves passages, how the answer is constrained to those passages, and how citations are returned. Also explain the limitations: scanned PDFs are not OCR-processed, provider access is external, and source PDFs are not retained.
