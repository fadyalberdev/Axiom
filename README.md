# AXIOM — AI-powered real estate platform for Egypt

[![CI](https://github.com/fadyalberdev/axiom/actions/workflows/ci.yml/badge.svg)](https://github.com/fadyalberdev/axiom/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20pgvector-3FCF8E?logo=supabase&logoColor=white)

AXIOM helps people in Egypt find homes to buy, rent or share. You can search in plain English or Arabic ("2 bedroom flat in Maadi under 15k"), chat with an assistant that only answers from real listings, and list a property through a guided wizard. Agencies, developers and partner universities get their own pages. Admins review listings before they go live.

All AI runs locally through [Ollama](https://ollama.com). No listing or user data is sent to an external AI API.

<!-- Screenshots: add images to docs/screenshots/ and reference them here, e.g.
![Search](docs/screenshots/search.png) -->

---

## Architecture

```mermaid
flowchart LR
    U[Browser] --> FE[Next.js 16 frontend<br/>React Query · Zustand · Tailwind]
    FE -->|public reads| SB[(Supabase Postgres<br/>+ pgvector · RLS)]
    FE -->|JWT| API[FastAPI backend]
    API --> SB
    API --> OL[Ollama<br/>axiom-llm · nomic-embed-text]
    API --> ST[Stripe<br/>subscriptions + webhooks]
    API --> RS[Resend<br/>transactional email]
    ST -->|signed webhook| API
```

- **Frontend** (`frontend/`): Next.js App Router with loading, error and empty states for each data page. Public pages read from Supabase directly. Anything that needs auth, AI or payments goes through the API.
- **Backend** (`backend/app/`): FastAPI, split into one module per domain (`listings`, `ai`, `auth`, `admin`, `subscriptions`, `stripe_webhooks`, …). Each module has its own router and Pydantic schemas.
- **Database** (`backend/sql/`): Postgres on Supabase, changed through dated SQL migrations. Embeddings are 768-dimension `pgvector` columns.

## How the AI works

| Feature | How it works |
|---|---|
| **Natural-language search** | The LLM pulls structured filters (city, price, bedrooms…) out of the query. The results combine those filters with vector similarity. |
| **Chat assistant (RAG)** | A scoring function decides whether a message is a property search or a general question. Searches pull **live listings from the database** into the prompt. General questions use hybrid (vector + keyword) retrieval over a knowledge base. Replies stream over SSE with inline listing cards. |
| **Grounding rules** | The system prompt forbids inventing listings, prices or addresses. Every fact has to come from data injected at request time. |
| **Fraud scoring** | Each listing gets a 0–1 score from price anomaly (30%), owner reputation (20%) and LLM consistency checks (50%), which helps admins review listings. |
| **Description writer** | Generates a listing description from the wizard's fields, with neighbourhood context from RAG. |
| **Fail-open design** | If Ollama is down, every AI feature degrades instead of breaking the page. Chat returns `ai_unavailable`, and amenity checks allow by default. |

More detail: [`docs/AI_FEATURES.md`](docs/AI_FEATURES.md)

## Engineering highlights

- **Auth and roles.** Supabase JWTs are verified on the backend (ES256 via JWKS, with an HS256 fallback). Admin-only routes check the role. A separate admin panel uses its own signed tokens.
- **Abuse protection.** Login, signup, admin login and AI endpoints are rate-limited per IP. Admin login refuses to work while the placeholder password is still configured.
- **Payments.** Every Stripe webhook's signature is verified. Handlers **upsert from the event's current state**, so Stripe retrying an event (which it does) can't create duplicate subscriptions. Failures return 500 on purpose, so Stripe retries.
- **Tests and CI.** **119 backend tests** (pytest) cover auth, listings, admin, AI and subscriptions, plus TypeScript checks and Playwright end-to-end specs. GitHub Actions runs on every push and PR.
- **Deployable.** The backend ships with a Dockerfile and a Railway config.

## Run it locally

**Requirements:** Node 20+, Python 3.11+, a Supabase project, and [Ollama](https://ollama.com).

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then fill in your Supabase keys and secrets
uvicorn app.main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

### 2. Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local   # Supabase URL, anon key, API URL
npm run dev                        # http://localhost:3000
```

### 3. AI models

```bash
ollama pull nomic-embed-text
ollama create axiom-llm -f path/to/Modelfile
```

### Tests

```bash
cd backend && python -m pytest tests/ -q     # backend (no real services needed; everything is mocked)
cd frontend && npx tsc --noEmit              # type check
```

## Project structure

```
backend/
  app/<domain>/router.py     one FastAPI router per domain
  app/ai/                    Ollama client, RAG retriever, fraud scoring
  sql/                       dated migrations
  tests/                     pytest suite
frontend/
  src/app/                   Next.js routes (App Router)
  src/components/            UI by feature
  tests/                     Playwright end-to-end specs
docs/                        API reference, schema, AI specs, setup, roadmap
```

## What I'd improve next

- **Shared rate limiting.** The limiter keeps counts in memory, so each server process counts separately. With more than one instance, the counts should move to Redis.
- **One admin model.** Admins currently sign in through a separate panel with shared credentials. Moving them onto normal user accounts with an `admin` role would give per-person audit trails.
- **Deployment.** The Docker and Railway config exist, but the app isn't live yet.

## Docs

- [`docs/SETUP.md`](docs/SETUP.md): detailed setup
- [`docs/API_REFERENCE.md`](docs/API_REFERENCE.md): endpoint contracts
- [`docs/BACKEND.md`](docs/BACKEND.md): backend architecture
- [`docs/DATABASE_SCHEMA.md`](docs/DATABASE_SCHEMA.md): tables, RLS and RPCs
- [`docs/AI_FEATURES.md`](docs/AI_FEATURES.md): AI feature specs
- [`docs/ROADMAP.md`](docs/ROADMAP.md): status and next steps
