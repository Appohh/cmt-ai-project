# cmt-ai-project

EAMT Conference Management Tool (CMT): React (Vite + TypeScript) frontend, FastAPI + SQLModel backend, MySQL 8.4 database (or optional local SQLite), and a pluggable AI engine for reviewer matching and topic tagging.

## Key Features

- **Role-based access control (RBAC):** `author`, `reviewer`, `organizer` (Chair), `admin`, and `guest` roles with Argon2 password hashing and JWT auth (including `jti` token revocation on logout).
- **Double-blind peer review:** PDF magic-byte (`%PDF-`) and 10 MB size validation, automatic author/XMP metadata stripping (`pre_check.py`), strict reviewer IDOR isolation, pre-release review locking until `notification_deadline`, and author/co-author Conflict-of-Interest (COI) enforcement.
- **Conference invitations:** Single-use, 7-day expiring invitation links (`/?invite=<token>`) stored as SHA-256 hashes.
- **Pluggable AI Engine:** PII-free reviewer recommendations (requiring explicit human confirmation — never auto-assigned) and academic topic tag generation supporting `local` TF-IDF, `ollama`, `gemini`, and `openai` with automatic fallback to Local TF-IDF.

## Requirements

- Docker Desktop (optional if you use SQLite via `DATABASE_URL`)
- Python 3.12+
- Node.js 20+ (includes `npm`)

## Getting Started

> **Reminder:** After every `git pull`, run `pip install -r requirements.txt` and `alembic upgrade head` in `backend/` (using the virtual environment).

### 1. Environment variables

**macOS / Linux (bash):**
```bash
cp .env.example .env
```

**Windows (PowerShell):**
```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edit `.env` to set your values:
- **Database:** `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` (or uncomment `DATABASE_URL=sqlite:///./cmt_local.db` to run locally without Docker).
- **Auth & storage:** `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `UPLOAD_DIR` (defaults to `uploads` inside `backend/`).
- **AI provider (optional):** `AI_PROVIDER` (`local` by default, or `ollama`, `gemini`, `openai`) and matching model/API key variables (`OLLAMA_*`, `GEMINI_*`, `OPENAI_*`).

### 2. Database (MySQL via Docker)

```bash
docker compose up -d
```

Starts the `cmt-mysql` (MySQL 8.4) container on `127.0.0.1:3306`. Any SQL client such as [TablePlus](https://tableplus.com/) can connect to it.

### 3. Backend (`http://127.0.0.1:8000/docs`)

**macOS / Linux (bash):**
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
fastapi dev app/main.py
```

**Windows (PowerShell):**
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\fastapi.exe dev app/main.py
```

### 4. Frontend (`http://localhost:5173`)

In a new terminal:

```bash
cd frontend
npm install
npm run dev
```

## AI Engine Configuration

All AI matching and topic-tag requests strip author/reviewer PII (sending only paper `title` + `abstract` and reviewer UUID + `expertise`). Chairs/Organizers and Admins can switch engines live in the UI (**Chair toolbar** or **Admin panel** via `GET`/`PATCH /ai/providers`).

| Provider | Mode | Default Configuration | Notes |
|---|---|---|---|
| **Local TF-IDF** | Built-in | `AI_PROVIDER=local` | Zero-config deterministic fallback (70% TF-IDF cosine + 30% term overlap) |
| **Ollama** | On-premise LLM | `OLLAMA_BASE_URL=http://localhost:11434`, `OLLAMA_MODEL=llama3.2` | No data leaves your machine; live reachability checked via `/api/tags` |
| **Google Gemini** | Cloud LLM | `GEMINI_API_KEY=...`, `GEMINI_MODEL=gemini-3-flash-preview` | Automatically falls back to `local` if unavailable or rate-limited |
| **OpenAI-compatible** | Cloud / Custom | `OPENAI_API_KEY=...`, `OPENAI_BASE_URL=https://api.openai.com/v1`, `OPENAI_MODEL=gpt-4o-mini` | Backend adapter (configurable via `.env` or `PATCH /ai/providers`) |

## Test Data (Local / Demo Only)

From `backend/` (with the database running and migrations applied):

```bash
# macOS / Linux (venv active)
python -m app.seed
```
```powershell
# Windows (PowerShell)
.\.venv\Scripts\python.exe -m app.seed
```

This seeds two conferences (`EAMT 2028` active and `EAMT 2027 (Released)`), 4 submissions with anonymized PDFs, 5 reviews, 2 invitations, and 9 demo accounts (all with password **`password`**):

| Email | Roles |
|---|---|
| `chair@example.com` | `organizer` |
| `organizer@example.com` | `organizer` |
| `author@example.com` | `author` |
| `reviewer@example.com` | `reviewer` |
| `reviewer2@example.com` | `reviewer` |
| `reviewer3@example.com` | `reviewer` |
| `admin@example.com` | `admin` |
| `guest@example.com` | `author`, `guest` |
| `demo@eamt.org` | `author`, `reviewer`, `organizer`, `admin` |

- **Open demo reviewer invitation token:** `eamt-2028-demo-reviewer-invite` (direct link: `http://localhost:5173/?invite=eamt-2028-demo-reviewer-invite`).

### Reset and reseed (deletes all data and uploaded demo PDFs)

**macOS / Linux (bash, from `backend/` with venv active):**
```bash
rm -f uploads/*.pdf
alembic downgrade base
alembic upgrade head
python -m app.seed
```

**Windows (PowerShell, from `backend/`):**
```powershell
Remove-Item -Force -ErrorAction SilentlyContinue uploads\*.pdf
.\.venv\Scripts\alembic.exe downgrade base
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\python.exe -m app.seed
```

## Running Tests

The repository includes 22 automated unit, security, and component/integration tests (matching `.github/workflows/tests.yml`), running against an isolated in-memory SQLite database.

From the repository root:

```bash
pip install -r backend/requirements.txt pytest   # if pytest is not installed yet
pytest -v
```

Filter by marker (`pytest.ini`):
```bash
pytest -m unit -v          # functional unit tests
pytest -m security -v      # security-focused unit & integration tests
pytest -m integration -v   # API & database component integration tests
```

## Project Structure

```text
cmt-ai-project/
├── backend/
│   ├── alembic/              # database migrations
│   └── app/
│       ├── main.py           # FastAPI app entrypoint, CORS & router registration
│       ├── seed.py           # local EAMT 2028 demo data seeder
│       ├── core/             # config.py, database.py, logging.py, security.py
│       ├── models/models.py  # SQLModel database tables
│       ├── auth/             # registration, login, logout (jti revocation)
│       ├── users/            # profile, password change, admin overview & roles
│       ├── conferences/      # conferences, chair overview, committee & invitations
│       ├── submissions/      # router, schemas, service, pre_check.py (PDF scrub)
│       ├── reviews/          # assignments, COI checks, double-blind views & scores
│       ├── notifications/    # invitation & editorial decision logging/notifications
│       └── ai/               # router, schemas, service, providers.py
├── frontend/src/             # React + TypeScript UI (Auth, Papers, Reviews, Chair, Admin, Profile)
├── tests/                    # unit/, security/, integration/ pytest suites
└── docs/                     # DBML database schema diagrams
```

**Why return schemas instead of models?** A model (`Conference`, `User`) represents the database table with all columns. A schema (`ConferencePublic`, `UserPublic`) exposes only the fields permitted to leave the API so sensitive fields such as `password_hash` or author PII in double-blind endpoints never leak. Always set a schema as `response_model`.

## Changing the Database

1. Add or edit a table in `backend/app/models/models.py`.
2. In `backend/` (venv active), generate a migration:
   ```bash
   alembic revision --autogenerate -m "describe your change"
   ```
3. Review the generated file in `backend/alembic/versions/`.
4. Apply it, then commit the model and migration together:
   ```bash
   alembic upgrade head
   ```

Never edit a migration that has already been pushed; create a new migration instead.
