# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a task-tracker REST API using FastAPI, practicing HTTP methods, JSON request and response bodies, and Pydantic validation. This advanced assignment assumes you are comfortable with Python functions, dictionaries, and type hints.

## 📝 Tasks

### 🛠️ Create and Run Your First Endpoint

#### Description
Start with a small success: create a FastAPI application that responds to a health check. Write your application from scratch in `main.py`.

#### Requirements
Completed program should:

- Use a virtual environment and install FastAPI with its standard dependencies:

  ```bash
  python -m venv .venv
  source .venv/bin/activate
  # On Windows PowerShell, use .venv\Scripts\Activate.ps1 instead.
  python -m pip install "fastapi[standard]"
  ```

- Define a FastAPI application named `app` in `main.py`.
- Run locally with `fastapi dev main.py` and serve `GET /health` with status `200` and the JSON body `{"status": "ok"}`.
- Make the interactive API documentation available at `http://127.0.0.1:8000/docs`; use it to try the health endpoint.

### 🛠️ Create and Retrieve Tasks

#### Description
Let students add homework tasks and view their to-do list. Use Pydantic models for input validation and response shapes, and an in-memory dictionary for storage; no database is needed.

#### Requirements
Completed program should:

- Define a task input model with a required `title` string of 1-100 characters and a `completed` boolean that defaults to `false`.
- Define a response model containing `id`, `title`, and `completed`, and apply response models to endpoints returning tasks.
- Implement `POST /tasks` with status `201`, returning the stored task with a server-generated positive integer ID. IDs must remain unique and must not be reused after deletion during the same server run.
- Implement `GET /tasks` with status `200`, returning a JSON array of tasks, or `[]` when none exist.
- Implement `GET /tasks/{task_id}` with status `200`, returning the matching task.
- Return `404` with a clear JSON `detail` message when a requested integer ID does not exist. Use FastAPI's `HTTPException` for this response.
- Return FastAPI's validation status `422` for a missing or empty title, a title longer than 100 characters, or a non-integer task ID.
- Keep data only in memory and document in your submission that restarting the server clears all tasks.

Example request body for `POST /tasks`:

```json
{
  "title": "Finish the API assignment"
}
```

Example response from a fresh server:

```json
{
  "id": 1,
  "title": "Finish the API assignment",
  "completed": false
}
```

### 🛠️ Update and Delete Tasks

#### Description
Complete the create, read, update, and delete (CRUD) workflow. Use `PUT` to replace a task's editable fields while keeping its ID unchanged.

#### Requirements
Completed program should:

- Implement `PUT /tasks/{task_id}` using a replacement model that requires both `title` and `completed`, with the same title constraints as creation.
- Return status `200` and the complete updated task after a successful replacement.
- Implement `DELETE /tasks/{task_id}` with status `204` and an empty response body.
- Return `404` with a clear `detail` message for updates or deletions targeting an unknown integer ID.
- Return `422` for invalid replacement bodies without modifying the stored task.
- Leave all other tasks unchanged when updating or deleting one task.

Example replacement body:

```json
{
  "title": "Finish the API assignment",
  "completed": true
}
```

### 🛠️ Verify Your API's Behavior

#### Description
Use the interactive documentation or an HTTP client to check that your API works for both valid and invalid requests. Save a short record of the checks in `api-checks.md` alongside your application.

#### Requirements
Completed submission should:

- Include `main.py`, `api-checks.md`, and a `requirements.txt` listing the dependencies needed to run the application.
- Record each check's HTTP method, path, request body when applicable, expected status, actual status, and response body (or explicitly note an empty body).
- Check the health endpoint, an initially empty task list, creation of two tasks with distinct IDs, and retrieval of one task.
- Replace one task, verify the other is unchanged, delete the replaced task, and confirm fetching or deleting it again returns `404`.
- Create another task after deletion and verify that its ID differs from every previously issued ID.
- Check missing, empty, and overlong titles on creation, a replacement missing `completed`, an invalid replacement title, and a non-integer path ID; confirm status `422` and unchanged stored data.
- Check retrieval, replacement, and deletion of an unknown integer ID, confirming status `404`.
- Include the local startup command and explain the in-memory storage limitation so another student can reproduce your checks.
