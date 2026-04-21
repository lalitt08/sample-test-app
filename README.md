# Task Management API

A simple REST API for managing tasks. Built with Flask.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Health check |
| GET | /tasks | List all tasks |
| POST | /tasks | Create a task |
| GET | /tasks/{id} | Get a task |
| PUT | /tasks/{id} | Update a task |
| DELETE | /tasks/{id} | Delete a task |

## Run locally

```bash
pip install -r requirements.txt
python app/main.py
```

## Run with Docker

```bash
docker build -t task-api .
docker run -p 8000:8000 task-api
```

## Example

```bash
# Create a task
curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "description": "Milk, eggs, bread"}'

# List tasks
curl http://localhost:8000/tasks
```
