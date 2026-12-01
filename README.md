# cmt-ai-project

Conference Management Tool (EAMT CMT): React + TypeScript frontend, FastAPI backend, MySQL 8.4 database (or optional SQLite), and pluggable AI reviewer matching & topic tags.

## Requirements

- Docker Desktop *(optional if using SQLite via `DATABASE_URL`)*
- Python 3.12+
- Node.js 20+

## Getting started

**1. Environment variables**

```bash
cp .env.example .env          # Windows PowerShell: Copy-Item .env.example .env
```

Set your DB passwords and `SECRET_KEY` in `.env` (or uncomment `DATABASE_URL=sqlite:///./cmt_local.db` to run without Docker). Optionally set `AI_PROVIDER` (`local`, `ollama`, `gemini`, `openai`).

**2. Database**

```bash
docker compose up -d
```

Starts MySQL 8.4 (`cmt-mysql`) on `127.0.0.1:3306`.

**3. Backend** → http://127.0.0.1:8000/docs

```bash
cd backend
python -m venv .venv
source .venv/bin/activate     # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
fastapi dev app/main.py
```

**4. Frontend** → http://localhost:5173 (in a new terminal)

```bash
cd frontend
npm install
npm run dev
```

> After every `git pull`, run `pip install -r requirements.txt` and `alembic upgrade head` in `backend/` (venv active).

## AI engine

- **Providers:** `local` TF-IDF (zero-config default + automatic fallback), `ollama` (on-premise, default `llama3.2`), `gemini` (`gemini-3-flash-preview`), and `openai` (`gpt-4o-mini`).
- **Configuration:** Set defaults in `.env` or switch live in the **Chair toolbar** / **Admin panel** (`GET`/`PATCH /ai/providers`).
- **Privacy & control:** Only paper `title`/`abstract` and reviewer `expertise` are sent (no author/reviewer PII), and AI matches always require manual confirmation.

## Test data (local only)

In `backend/` (venv active):

```bash
python -m app.seed
```

Seeded accounts (password: **`password`**):
- `chair@example.com`, `organizer@example.com` (organizer)
- `author@example.com` (author), `guest@example.com` (author, guest)
- `reviewer@example.com`, `reviewer2@example.com`, `reviewer3@example.com` (reviewer)
- `admin@example.com` (admin), `demo@eamt.org` (all roles)
- Open demo invite token: `eamt-2028-demo-reviewer-invite` (`http://localhost:5173/?invite=eamt-2028-demo-reviewer-invite`)

Reset and reseed (**deletes all data & uploaded PDFs**, run in `backend/` with venv active):

```bash
rm -f uploads/*.pdf           # Windows PowerShell: Remove-Item -Force -ErrorAction SilentlyContinue uploads\*.pdf
alembic downgrade base
alembic upgrade head
python -m app.seed
```

## Tests

From the repository root (runs 22 unit, security, and integration tests against in-memory SQLite):

```bash
pip install -r backend/requirements.txt pytest   # if pytest is not installed
pytest -v                                      # or filter: -m unit / -m security / -m integration
```

## Structure

```text
backend/app/
├── main.py            # FastAPI app & router registration
├── seed.py            # local EAMT 2028 demo data
├── core/              # config, database, audit logging, security (Argon2, JWT, RBAC, PDF check)
├── models/models.py   # SQLModel database tables
├── auth/              # register, login, logout (JWT revocation)
├── users/             # profile, password, admin user/role management
├── conferences/       # conferences, chair overview, committee & invitations
├── submissions/       # upload, edit, withdraw, PDF metadata scrub, decisions
├── reviews/           # assignments, COI checks, double-blind views & scores
├── notifications/     # invitation & decision notifications
└── ai/                # matching, topic tags & providers (local, ollama, gemini, openai)
frontend/              # React + TypeScript UI
tests/                 # unit, security & integration tests
docs/                  # DBML database schemas
```

Always return public schemas (`ConferencePublic`) as `response_model` instead of raw SQLModel tables (`Conference`), so sensitive fields like `password_hash` or author PII never leak.

## Changing the database

1. Update `backend/app/models/models.py`.
2. In `backend/` (venv active), run `alembic revision --autogenerate -m "describe change"`.
3. Review the new file in `backend/alembic/versions/`, run `alembic upgrade head`, and commit both together. Never edit pushed migrations.
