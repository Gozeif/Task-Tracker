# Task Tracker

A simple Python command-line application for managing a task list stored in PostgreSQL.
This project provides basic create/read/update/delete operations on tasks and persists them in a PostgreSQL database.

## Features

- Add, edit, delete, and list tasks
- Task persistence using a PostgreSQL database
- Structured code with separate modules for database access, business logic, and models

## Prerequisites

- Python 3.10 or newer
- A virtual environment (recommended)

## Setup

### Git Clone

1. Clone the repository if you haven't already:

   ```bash
   git clone https://github.com/Gozeif/Task-Tracker.git "Task Tracker"
   cd "Task Tracker"
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows
   .\.venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Docker Setup

Create a `.env` file with `POSTGRES_USER`, `POSTGRES_DB`, `DB_PORT` and `DEBUG`, and put the database password in `run/secrets/db_password.txt`. Then run:

```bash
docker compose run --rm app add "Buy milk"
docker compose run --rm app list
```

The database starts automatically.

## Configuration

The application stores data in a PostgreSQL database.
config.py looks for the database password as a docker secret, and falls back to an environment variable if not found.

## Usage

Run commands from the project root folder:

```bash
python -m src.main add "Buy milk" --description "Two cartons"
python -m src.main list
python -m src.main list --status todo
python -m src.main update status {task_id} done
python -m src.main remove {task_id}
```

`update` also accepts `title` and `description` in place of `status`.

Run the docker container using:

```bash
docker compose run --rm app {command} {options}
```

## Project Structure

```text
Task Tracker/
├── db/                   # SQL database schema and migrations
│   └── init.sql          # Database schema initialization
├── src/                  # Core application logic
│   ├── config.py         # Secret & Env loading logic
│   ├── database.py       # Persistence layer
│   ├── logic.py          # Business rules
│   ├── main.py           # CLI entry point
│   └── models.py         # Data classes
├── compose.yaml          # Multi-container orchestration
├── Dockerfile            # App image configuration
├── requirements.txt      # App dependencies
└── README.md             # You are here
```

Created as a solution for the [Task Tracker](https://roadmap.sh/projects/task-tracker) challenge from [roadmap.sh](https://roadmap.sh/).
