# Task API

A small CRUD API for managing a to-do list, built with FastAPI. Data is stored in memory — it resets whenever the server restarts.

## Run it

```bash
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn
uvicorn main:app --reload --port 8000
```

Server runs at `http://localhost:8000`. Interactive docs (Swagger UI) at `http://localhost:8000/docs`.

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

Status codes: `200` reads, `201` create, `204` delete, `400` invalid input, `404` unknown id.

## Example

```
curl -i http://localhost:8000/tasks
```
HTTP/1.1 200 OK
date: Wed, 15 Jul 2026 20:24:04 GMT
server: uvicorn
content-length: 181
content-type: application/json
