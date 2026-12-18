# 📘 Assignment: Persistent Task Tracker with SQLite

## 🎯 Objective

Extend your [FastAPI task tracker](../building-rest-apis-with-fastapi/README.md) so tasks survive a server restart using Python's built-in `sqlite3`. In this intermediate, 30–45 minute lesson, practice parameterized SQL while keeping your existing API's behavior.

## 📝 Tasks

### 🛠️ Set Up Local Storage (5–8 minutes)

#### Description
Start with your completed FastAPI project and its working virtual environment. Download [database.py](./database.py) into the same folder as your `main.py`; this scaffold supplies the schema, connection cleanup, and transaction handling so you can focus on the endpoints.

#### Requirements
Completed program should:

- Use only a local `tasks.sqlite` file for storage: no database server, external services, ORM, or additional database package. Do not install `sqlite3` with pip; it comes with Python.
- Import `connection` and `init_db` from `database`. Initialize the schema at application startup using the following lifespan setup, merging it into any existing lifespan rather than creating a second application:

  ```python
  from contextlib import asynccontextmanager
  from fastapi import FastAPI
  from database import connection, init_db

  @asynccontextmanager
  async def lifespan(app: FastAPI):
      init_db()
      yield

  app = FastAPI(lifespan=lifespan)
  ```

- Keep your existing routes and Pydantic models. Use synchronous `def` task endpoints for these blocking SQLite operations; open each connection inside the endpoint with `with connection() as db:` rather than sharing a global connection.
- Run `fastapi dev main.py` and confirm `GET /health` still returns `200` with `{"status": "ok"}`. Startup should create the database beside the scaffold without clearing existing data.
- Explain that `INTEGER PRIMARY KEY AUTOINCREMENT` gives each task a database-generated ID that will not be reused after committed deletion, including across restarts. Do not reset the table or SQLite's ID sequence.

### 🛠️ Move CRUD Operations into SQLite (18–25 minutes)

#### Description
Replace the in-memory dictionary and ID counter with database operations. Use the example and SQL hints below; your existing request validation and response models should still do their jobs.

#### Requirements
Completed program should:

- Create tasks using `?` placeholders and a separate tuple of values, never SQL string interpolation. Adapt this pattern to your existing creation endpoint and input variable:

  ```python
  with connection() as db:
      cursor = db.execute(
          "INSERT INTO tasks (title, completed) VALUES (?, ?)",
          (task.title, int(task.completed)),
      )
      row = db.execute(
          "SELECT id, title, completed FROM tasks WHERE id = ?",
          (cursor.lastrowid,),
      ).fetchone()
  return dict(row)
  ```

  The scaffold commits successful writes on leaving the `with` block, rolls back failed operations, and always closes the connection. Rows support column names; convert them to dictionaries before returning them. Keep response models so SQLite's `0`/`1` completion values become JSON `false`/`true`.

- Adapt the other endpoints using these SQL hints. Pass a one-item tuple such as `(task_id,)` for one placeholder; call `.fetchall()` for a list and `.fetchone()` for one task:

  ```sql
  SELECT id, title, completed FROM tasks ORDER BY id;
  SELECT id, title, completed FROM tasks WHERE id = ?;
  UPDATE tasks SET title = ?, completed = ? WHERE id = ?;
  DELETE FROM tasks WHERE id = ?;
  ```

- Preserve the endpoint contract:
  - `POST /tasks`: `201`, returning `id`, `title`, and boolean `completed`; completion defaults to `false`.
  - `GET /tasks`: `200`, returning an array of task objects or `[]`.
  - `GET /tasks/{task_id}`: `200`, returning one task.
  - `PUT /tasks/{task_id}`: `200`, replacing both required editable fields while keeping the ID, and returning the updated task.
  - `DELETE /tasks/{task_id}`: `204` with no response body.
- Treat a missing selected row (`None`) or an update/delete cursor's `rowcount` of `0` as an unknown ID: raise `HTTPException` with status `404` and a clear `detail` message. For an update, fetch the updated task within the same connection after checking `rowcount`.
- Keep existing `422` validation for missing, empty, or over-100-character titles, a replacement missing either editable field, and non-integer path IDs. Invalid requests must not change stored data; changing one task must not affect another.

### 🛠️ Prove Tasks Survive a Restart (7–12 minutes)

#### Description
Use `/docs` or your existing HTTP client to record a short persistence check in `persistence-checks.md`. Stop and restart the server using the same project files and database; do not delete the database between checks.

#### Requirements
Completed submission should:

- Include your updated `main.py`, the supplied `database.py`, dependency list, and `persistence-checks.md`. Keep the generated database local rather than submitting it.
- Record each request's method, path, body if needed, expected and actual status, and response body (or explicitly note an empty body).
- Create two tasks, A and B. Use a title containing an apostrophe, such as `Read teacher's notes`, for A to check that parameter binding handles it correctly.
- Replace A's title and completion state, delete B, then restart the server. Confirm A retains its ID and updated fields, B still returns `404`, and the task list contains A but not B.
- Create C after restarting and confirm its ID is greater than both A's and B's IDs. This verifies deletion and restart do not cause ID reuse.
- Reuse your previous API checks to confirm unchanged health, validation, unknown-ID, and empty-delete-body behavior. In particular, try an invalid replacement of A, then fetch A to confirm its saved data is unchanged.
- Explain in one sentence why the tasks now survive restarting the server and why deleting `tasks.sqlite` would remove them.
- **Optional stretch, outside the core lesson:** install `pytest` and `httpx` with `python -m pip install pytest httpx`, then automate one persistence check using FastAPI's `TestClient`. Set `database.DB_PATH` to a file inside pytest's `tmp_path` with `monkeypatch.setattr` before entering `with TestClient(app) as client:`. Create a task in one client context and retrieve it in a second context using the same temporary file; never run tests against your lesson database.
