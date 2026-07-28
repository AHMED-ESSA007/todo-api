# Task API

A small CRUD API for managing a to-do list, built with FastAPI. Data is
stored in **SQLite** — it survives server restarts, because it lives in a
file called `tasks.db` instead of in the program's memory.

## Why SQLite

SQLite was chosen because it's a single file with zero setup — no server to
install, no separate process to run. Opening `tasks.db` for the first time
creates it automatically. That makes it perfect for a small project like
this: the whole database is one file that anyone can clone, run, and get
working in minutes, and it's easy to inspect directly with a tool like DB
Browser for SQLite.

## Run it

```bash
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn
uvicorn main:app --reload --port 8000
```

Server runs at `http://localhost:8000`. Interactive docs (Swagger UI) at
`http://localhost:8000/docs`.

The database file `tasks.db` is created automatically on first run, with
the `tasks` table and three seed tasks. It's gitignored — a fresh clone
always starts from a clean, freshly seeded database. Restarting the server
does **not** duplicate the seed data (the seed only runs when the table is
empty).

## Endpoints

| Method | Path            | Description                    |
|--------|-----------------|---------------------------------|
| GET    | `/`             | API info                        |
| GET    | `/health`       | Health check                    |
| GET    | `/tasks`        | List all tasks                  |
| GET    | `/tasks/{id}`   | Get a single task               |
| POST   | `/tasks`        | Create a task                   |
| PUT    | `/tasks/{id}`   | Update a task                   |
| DELETE | `/tasks/{id}`   | Delete a task                   |

Status codes: `200` reads, `201` create, `204` delete, `400` invalid input,
`404` unknown id. Identical to the in-memory version from Assignment 1 —
only the storage underneath changed.

## Proving persistence

Created a task and updated another via `curl`, then stopped the server
entirely and started it again. `GET /tasks` showed the same data —
nothing reset, because it now lives in `tasks.db` on disk instead of in a
variable in memory.

## Exploring the database by hand (Stage 4)

Opened `tasks.db` in DB Browser for SQLite and ran:

```sql
SELECT * FROM tasks WHERE done = 1;
```

This returned 1 row — the "Walk the dog" task (`id=2`, `done=1`) —
confirming DB Browser and the running API read the exact same file, with no
syncing step between them.

![tasks.db in DB Browser](screenshots/db-browser.png)

## Example

```
curl -i http://localhost:8000/tasks
```