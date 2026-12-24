# GDSC ENET'com — Software Engineering Department

This repository hosts the sessions and hands-on projects for the **Software Engineering Department** at **GDSC ENET'com** (Google Developer Student Club).

The curriculum teaches **AI Engineering from scratch**. Sessions build up from developer tooling and backend fundamentals — Git & GitHub, FastAPI, databases with SQLAlchemy — to working with large language models, prompting, structured outputs, and the Gemini API.

Each session's presentation is a **self-contained HTML file** — no install or build step needed. Hands-on project code and demos live alongside the slides.

## Sessions

| # | Topic | Presentation | Hands-on material |
|---|-------|--------------|-------------------|
| 01 | Git & GitHub: From Zero to Collaborative Workflow | `01-git-github/git-github-presentation.html` | — |
| 02 | FastAPI Fundamentals | `02-fastapi/presentation/fastapi-deck.html` | `02-fastapi/backend` (API) · `02-fastapi/frontTemplate` (Next.js UI) |
| 03 | Databases & ORMs | `03-sqlalchemy/presentation/presentation.html` | `03-sqlalchemy/project` (FastAPI + PostgreSQL + Next.js) |
| 04 | AI Introduction | `04-ai-introduction/presentation/presentation.html` | `04-ai-introduction/DEMO/gemini_live_demos.py` |

## Viewing a presentation

Open the HTML file directly in a browser:

```bash
xdg-open 01-git-github/git-github-presentation.html
```

Use the on-screen controls to move through the slides; `←` / `→` and `Space` also navigate. The SQLAlchemy and AI decks support `T` to toggle the theme and `F` for fullscreen, and the FastAPI deck shows all shortcuts with `?`.

## Running the hands-on projects

### 02 — FastAPI

Backend (requires [uv](https://docs.astral.sh/uv/)):

```bash
cd 02-fastapi/backend
uv sync
uv run fastapi dev main.py
```

API and interactive docs: http://localhost:8000/docs

Frontend (requires [pnpm](https://pnpm.io/)):

```bash
cd 02-fastapi/frontTemplate
printf 'NEXT_PUBLIC_API_URL=http://localhost:8000\n' > .env
pnpm install
pnpm dev
```

### 03 — SQLAlchemy project

Start PostgreSQL (requires Docker):

```bash
cd 03-sqlalchemy/project
cp .env.example .env
docker compose up -d
```

Backend:

```bash
cd 03-sqlalchemy/project/backend
uv sync
uv run fastapi dev main.py
```

Frontend:

```bash
cd 03-sqlalchemy/project/frontend
printf 'NEXT_PUBLIC_API_URL=http://localhost:8000\n' > .env
pnpm install
pnpm dev
```

### 04 — AI live demos

Get an API key from [Google AI Studio](https://aistudio.google.com/), then install dependencies, set `GEMINI_API_KEY`, and uncomment the demo you want to run at the bottom of `gemini_live_demos.py`:

```bash
cd 04-ai-introduction/DEMO
pip install google-genai pydantic
export GEMINI_API_KEY="your-api-key"
python gemini_live_demos.py
```

## About GDSC ENET'com

GDSC ENET'com (Google Developer Student Club) is a student community for developers. Its Software Engineering Department teaches AI Engineering from scratch through sessions that mix theory with hands-on project work.
