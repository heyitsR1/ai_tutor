# Siksak AI Tutor

<p align="center">
  <img src="ai_tutor.svg" alt="Siksak AI Tutor" width="100" height="100" />
</p>

An AI tutor that remembers what you've learned. It quizzes you, tracks which
topics you're weak on, and brings them back for review later. Built for a
university AI course (Dec 2025).

## What it does

- **Chat with memory.** Facts about the learner (level, goals, topics studied)
  are saved as embeddings in Postgres and pulled back by similarity on later
  messages, so the tutor doesn't start from zero each session.
- **Tool calls.** The model can call six tools: `save_memory`,
  `update_concept_state`, `manage_gamification`, `present_quiz`, `web_search`
  (DuckDuckGo) and `generate_cheatsheet`. It loops up to 5 tool rounds per message.
- **Simple spaced repetition.** After a quiz, a topic is scheduled for review in
  1, 3 or 14 days depending on how well it went.
- **XP, levels and streaks** to keep people coming back.
- **Swappable model.** Claude by default; Groq or a local model (Ollama) through
  an OpenAI-compatible API.

## How memory works

1. Text to remember goes through `all-MiniLM-L6-v2` (sentence-transformers),
   giving a 384-number vector.
2. It's stored in the `memories` table in a pgvector `Vector(384)` column, with
   the user id and JSON metadata (category, review dates).
3. On each new message, the message is embedded the same way and the closest
   memories for that user are fetched by L2 distance (`ORDER BY embedding <-> query LIMIT k`).
4. Those memories go into the prompt next to the recent chat history.

Code: `backend/app/memory.py`, `backend/app/models.py`.

## Architecture

```
React + Vite (5173)  ──HTTP──▶  FastAPI (8000)
                                  ├─ main.py    endpoints
                                  ├─ agent.py   tool-calling loop
                                  ├─ llm.py     Claude / Groq / local
                                  └─ memory.py  embeddings + search
                                        │
                                        ▼
                         Postgres 16 + pgvector (5435 on host)
                         users · conversations · messages · memories
```

## Stack

- **Backend:** Python 3.11, FastAPI, async SQLAlchemy, Alembic, sentence-transformers
- **Database:** PostgreSQL 16 with pgvector
- **Frontend:** React 19, Vite, TypeScript, Tailwind
- **Infra:** Docker Compose (database, backend and frontend; the backend waits for the database healthcheck)

## Run it

```bash
echo "ANTHROPIC_API_KEY=your_key" > .env
docker compose up --build
```

Frontend: http://localhost:5173 · API docs: http://localhost:8000/docs

## Main endpoints

| Method | Path | What it does |
|---|---|---|
| POST | `/conversations` | Start a chat |
| POST | `/conversations/{id}/messages` | Send a message (runs the agent loop) |
| GET | `/memories` | List a user's saved memories |
| DELETE | `/memories` | Clear a user's memories |
| GET | `/users/{id}/stats` | XP, level, streak |
| POST | `/users/{id}/settings/model` | Pick the model provider |

## How it was built

I wrote the first version by hand for a class, then used AI (Claude) heavily
to add features before the deadline. Known gaps: no automated tests, no auth
(users are picked by id), and the database password in `docker-compose.yml`
is a local-dev default.
