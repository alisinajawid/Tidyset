# Tidyset

Find what is wrong with a spreadsheet, and fix it step by step, without writing code.

Upload a CSV or Excel file. Tidyset profiles every column, checks it against quality rules,
flags unusual values, and shows you exactly which cells have problems and why. It then
suggests fixes. You preview each change on your data and approve it before it happens. The
original file is never changed: every fix makes a new version, and you can view or download
any version, the original included.

![The Overview page: a summary of the problems and a map of where they are](docs/guide/img/overview.jpg)

## What it does

- **Profile**: row and column counts, the type of each column (with the reason it was chosen),
  missing values, distinct values and number statistics.
- **Quality checks**: completeness, uniqueness, validity and consistency, with the rows and
  example values behind every finding. Optional rules for required columns, allowed ranges,
  expected types, date formats and totals (for example `quantity × price = total`).
- **Unusual values**: an IQR check on number columns, plus an optional Isolation Forest.
- **Suggested fixes**: each finding becomes a proposed fix with a plain-language explanation
  and its risks. Problems that only a person can judge, such as unusual values or totals that
  don't add up, are marked for review instead.
- **10 cleaning operations**: remove duplicates, remove empty rows, trim spaces, change case,
  replace values, handle missing values, convert types, standardize dates, map categories,
  and rename or drop columns.
- **Plain-language requests**: type "remove the empty rows and make all dates YYYY-MM-DD" and
  get a plan of steps to preview.
- **Versions and history**: every applied step makes a new version. The history lists them, and
  you can save a set of steps as a recipe to replay on next month's file.
- **Export**: download any version as CSV or Excel. Cells that would run as spreadsheet formulas
  are made safe.
- **Accounts**: sign in with Google or an email link (no passwords). Each user sees only
  their own files.

![The Clean page: a plan of steps with a preview before anything changes](docs/guide/img/clean.jpg)

## How AI is used, and how it is limited

AI is optional. Without it, the checks, suggested fixes and cleaning tools all work. With a
provider configured, AI can write fixes, turn plain-language requests into plans, suggest
quality rules and answer questions about a dataset.

- **The AI never sees the file.** It receives a summary: column names and types, counts, value
  patterns (`Bishkek` becomes `Aaaaaaa`) and a few examples with emails, phone numbers and
  long numbers masked. Everything is sent inside data fences, so text in a cell can't act as
  an instruction.
- **The AI only proposes.** Every suggestion is checked by code against the real data before you
  see it. It must point to a real problem, use an allowed operation with valid settings, use
  columns that exist and only the ones the problem is about, and suit their type. It must not
  invent values, must actually change something, and must never remove more than half of the
  rows. Blocked suggestions are listed with the reason
  ([`ai_guardrails.py`](backend/app/services/ai_guardrails.py)).
- **Nothing runs without your approval.** AI suggestions go through the same preview →
  approve → apply flow as the rule-based ones.
- **Several free providers, one fallback chain.** Groq, Google Gemini, OpenRouter or a local
  Ollama model. If one fails or is rate-limited, the next one answers. If none answers, the
  rule-based suggestions are shown.
- **Every AI result records its provider, model and prompt version.** Prompts and answers are
  not stored.
- **Each user has a daily AI limit** (`AI_DAILY_LIMIT`, default 50 requests per 24 hours).

## Tech stack

| Part | Technology |
|---|---|
| API | Python 3.12, FastAPI, Pydantic, pandas, pyarrow, scikit-learn |
| Database | PostgreSQL on Supabase (SQLite for local development), SQLAlchemy, Alembic |
| Website | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Sign-in | Supabase Auth (Google, email link or code), emails sent through Resend |
| AI | Groq, Google Gemini, OpenRouter, Ollama, through one provider layer |

## Quick start

You need Python 3.10 or newer and Node.js 20.9 or newer. Run the API and the website in two
terminal windows, both starting in the folder that contains this README.

**1. API**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
python -m alembic upgrade head
python -m uvicorn app.main:app --reload
```

**2. Website**

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Open http://localhost:3000. With the example settings the app runs in **dev mode**: no sign-in,
one local user and a local SQLite database (`backend/dev.db`).

**3. Try it**

Upload `evaluation/fixtures/messy_customers.csv`, a small invented file with empty rows, extra
spaces, mixed date formats and spelling variants. To try the AI features without any keys, add
`LLM_CHAIN=fake` to `backend/.env` and restart the API. That uses an offline demo answerer. It is
not a language model, but the whole flow can be tried with it.

API documentation: http://localhost:8000/docs · Health check: http://localhost:8000/api/health

## Configuration

Settings come from environment variables or `backend/.env` and `frontend/.env.local`. Both
`.env.example` files explain every setting. Real `.env` files are ignored by git; keep keys and
passwords only there, never in the frontend or in commits.

### Accounts (Supabase)

1. Create a Supabase project. Note the project URL, the publishable (anon) key and the
   "Session pooler" database connection string.
2. **Google sign-in:** create an OAuth client in Google Cloud, then enter its client ID and
   secret under Supabase → Authentication → Sign In / Providers → Google.
3. **Email links:** create a Resend API key and verify a sending domain, then enter Resend's
   SMTP details under Supabase → Authentication → Emails → SMTP settings.
4. Under Supabase → Authentication → URL Configuration, add `http://localhost:3000` (and later
   your production address) to the redirect URLs.
5. In `backend/.env` set `AUTH_MODE=supabase`, `SUPABASE_URL` and `DATABASE_URL`, then run
   `python -m alembic upgrade head`.
6. In `frontend/.env.local` set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
7. Restart both servers. `python scripts/check_setup.py` (inside `backend`) checks the
   database, tables and sign-in settings.

### AI providers

Create free keys at [Groq](https://console.groq.com), [Google AI Studio](https://aistudio.google.com)
and/or [OpenRouter](https://openrouter.ai), and add them to `backend/.env`:

```
LLM_CHAIN=groq,gemini,openrouter
GROQ_API_KEY=...
GEMINI_API_KEY=...
OPENROUTER_API_KEY=...
```

The order of `LLM_CHAIN` is the order of preference; list only the providers you have keys for.
`ollama` runs a model on your own computer, with no key and nothing leaving the machine. Free
tiers change their models often. If a provider reports `bad_request`, look up a current model
name in its dashboard and set `GROQ_MODEL`, `GEMINI_MODEL` or `OPENROUTER_MODEL`.

Check each key with `python scripts/check_ai.py` (inside `backend`). It prints OK or the reason
for each provider and never prints a key.

## Project structure

```
backend/        FastAPI API
  app/
    api/        routes
    core/       settings, logging, errors, request IDs
    db/         database models
    llm/        AI providers, fallback chain, prompts, masking, tracing
    schemas/    request and response models (the API contract)
    services/   uploads, profiling, checks, anomalies, cleaning, suggestions, AI guardrails, export
  migrations/   database migrations (Alembic)
  scripts/      check_setup.py, check_ai.py
  tests/        pytest tests (offline, no keys needed)
frontend/       Next.js website
  src/app/          pages
  src/components/   page sections, charts, forms
  src/lib/          API client, types, sign-in
evaluation/     example files with known problems, test cases, benchmark runner and results
docs/           API contract, deployment guide, user guide, demo script
```

## Tests and benchmarks

```bash
cd backend
source .venv/bin/activate
python -m pytest -q
```

The tests run offline with a scripted fake AI provider, so no keys or network are needed. They
include every AI safety case: a change that weakens a guardrail makes them fail.

For the website: `npm run lint` and `npm run build` inside `frontend`.

The benchmark runner measures issue detection, plan accuracy, guardrails, transformation
correctness, before-and-after quality and speed on the example files, and writes CSV files to
`evaluation/results/`:

```bash
backend/.venv/bin/python -m evaluation.run                                  # offline
backend/.venv/bin/python -m evaluation.run --experiment e2 --models groq,gemini  # real models, needs keys
```

`evaluation/evaluate_guardrails.py` runs only the AI safety cases and prints a summary. They
include unknown operations, columns that don't exist, invented values, prompt injection hidden in
a cell, and provider failures.

## Deployment

The website runs on Vercel, the API as a container on any host with HTTPS (a `Dockerfile` is in
`backend/`), and the database and sign-in on Supabase. Steps and settings:
[docs/deployment.md](docs/deployment.md).

## Data handling

- Uploaded files are kept as working copies for `DATASET_TTL_HOURS` (default 24) and can be
  deleted at any time; reports stay. Each user sees only their own data.
- Production refuses dev mode, so every request needs a valid sign-in.
- Uploads are limited by size (`MAX_UPLOAD_MB`), and Excel files also by how large they become
  when unpacked (`MAX_XLSX_UNCOMPRESSED_MB`).
- Every error has the shape `{"error": {"code", "message", "details", "request_id"}}`, and every
  response carries an `X-Request-ID` that also appears in the server log.

Full API reference: [docs/api-contract.md](docs/api-contract.md).

## Troubleshooting

- **`.venv/bin/...: No such file or directory` after moving or renaming the folder:** a virtual
  environment stores its full path. Delete `backend/.venv` and create it again (step 1 of the
  quick start).
- **The website shows old styling or a blank page:** stop `npm run dev`, delete
  `frontend/.next`, and start it again.
- **"Server is not answering":** the API isn't running, or isn't on port 8000 (`BACKEND_URL` in
  `frontend/.env.local`).
- **A file says its working copy has expired:** working copies last `DATASET_TTL_HOURS`. Upload it
  again.
