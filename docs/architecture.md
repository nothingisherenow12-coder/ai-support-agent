# Architecture

## System context

```mermaid
flowchart LR
    Staff[Support staff] --> UI[React + TypeScript workspace]
    UI -->|HTTPS / JSON / HttpOnly cookie| API[FastAPI application]
    API --> AUTH[Session and role checks]
    API --> ROUTER{AI intent routing}
    ROUTER -->|Knowledge| EMBED[Gemini embeddings]
    EMBED --> VEC[(PostgreSQL + pgvector)]
    VEC --> GROQ[Groq grounded answer]
    ROUTER -->|Data| TOOLS[Allow-listed support tools]
    TOOLS --> DB[(PostgreSQL)]
    ROUTER -->|Action| PLAN[Validated proposal]
    PLAN --> HUMAN[Human review]
    HUMAN -->|Approved only| EXEC[Transactional action executor]
    EXEC --> DB
    API --> AUDIT[Selected audit events]
    AUDIT --> DB
```

## Request paths

### Knowledge question

1. The authenticated user submits a question in the React workspace.
2. FastAPI routes the request to the AI orchestrator or direct knowledge endpoint.
3. Gemini creates a query embedding. The retrieval service finds nearby non-empty vector chunks in pgvector and applies the configured relevance cutoff (resume/CV questions use filename filtering).
4. Groq receives only the question and retrieved passages. Its structured response is validated against a Pydantic schema.
5. The API returns the answer, answerable flag, and document/chunk citations. If the evidence is insufficient, it returns a fixed fallback answer.

### Data lookup

The intent classifier and tool selector choose from application-defined customer and ticket operations. The selected tool validates its arguments and queries SQLAlchemy models. The language model does not construct or execute SQL.

### Write action

The action planner creates a validated proposal. The API persists it as `proposed`; a permitted user explicitly approves or rejects it. Only an `approved` proposal can reach the executor. The executor locks the proposal row, validates referenced records, writes the ticket and marks the action `executed` in one transaction.

## Persistence

PostgreSQL stores workspace users, customers, tickets, action proposals, audit events, conversation history, document metadata, extracted document chunks, and 768-dimensional embeddings. Alembic manages schema changes. Uploaded PDF files are parsed from a temporary file and removed afterward; the original PDF is not retained.

## Trust boundaries and controls

- The browser stores the session in an HttpOnly cookie; backend routes enforce authentication and role checks.
- The frontend is not trusted for authorization. API dependencies enforce permissions.
- AI output is parsed and schema-validated before application code uses it.
- Data access uses explicit business tools. AI-proposed writes require human approval and are enforced by backend state transitions.
- CORS and request-origin checks limit browser origins. Public deployments still need HTTPS and edge-level login throttling.
- PDF size and signature are checked; malware scanning and OCR are not implemented.

## Deployment shape

For local/container use, Docker Compose runs PostgreSQL with pgvector, the API, and an Nginx-served frontend. Nginx proxies `/api` to FastAPI and throttles login requests. The web and database ports bind to loopback. A public deployment must provide a TLS edge, managed secrets, persistent database, monitoring, and encrypted off-site backups. For multi-instance API deployments, run Alembic as a one-time deployment job rather than concurrently in each application startup.
