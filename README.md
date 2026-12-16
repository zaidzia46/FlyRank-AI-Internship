# FlyRank AI Internship

A collection of backend and AI-focused assignments completed as part of the **FlyRank AI Internship**. The repository follows the progression of the work: starting with a small FastAPI application, moving into database-backed APIs and authentication, and then building web-scraping and LLM-powered workflow applications.

> **Repository:** [zaidzia46/FlyRank-AI-Internship](https://github.com/zaidzia46/FlyRank-AI-Internship)

## Repository overview

| Folder / file | What it contains | Main technologies |
|---|---|---|
| `week1.py` | A minimal FastAPI application with a home route and a route returning the intern's name. | Python, FastAPI |
| `week3-sqlite-crud/` | A task-management REST API with persistent SQLite storage and CRUD operations. | Python, FastAPI, SQLite, Pydantic |
| `week3-A3-Containerize/` | A PostgreSQL-backed version of the task API, using a repository interface and Docker configuration for the database. | Python, FastAPI, PostgreSQL, psycopg2, Docker Compose |
| `week4-Auth-Login&protect/` | An authentication API with signup, login, JWT-protected routes, logout token blacklisting, and Swagger documentation. | Node.js, Express, PostgreSQL (NeonDB), bcryptjs, jsonwebtoken, Swagger |
| `week5-polite-scrapper/` | A polite scraper for the Books to Scrape practice website, with caching, parsing, normalization, validation, error reporting, and tests. | Python, Requests, Beautiful Soup, Pydantic, pytest |
| `week6-AI-API/` | An LLM-backed support-message triage API that returns a validated category, urgency, confidence score, and reason. | Python, FastAPI, OpenAI-compatible API, Pydantic, pytest |
| `week7-AI-Decision-Flow/` | A visual editor and executor for workflows made of AI-powered YES/NO decision nodes. | Python, Flask, Dash, Cytoscape, Inngest, OpenAI-compatible API, pytest |

The repository contains folders for Weeks 1, 3, 4, 5, 6, and 7. There is no Week 2 folder in the current repository.

---

## Work and concepts covered

### 1. FastAPI introduction — `week1.py`

A small FastAPI application that exposes:

- `GET /` — returns a welcome message.
- `GET /name` — returns the intern's name.

This is the starting point for the API work in the repository.

### 2. Task CRUD API with SQLite — `week3-sqlite-crud/`

A REST API for creating and managing tasks. Task records are stored in a local `tasks.db` SQLite database, so they remain available after the application restarts.

**Implemented endpoints**

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/tasks` | List all tasks |
| `GET` | `/tasks/{id}` | Retrieve one task |
| `POST` | `/tasks` | Create a task |
| `PUT` | `/tasks/{id}` | Update a task |
| `DELETE` | `/tasks/{id}` | Delete a task |

The project initializes its database and table at application startup, inserts sample tasks when the table is empty, and uses a Pydantic model to validate task input.

**Run locally**

```bash
cd week3-sqlite-crud

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload
```

The API runs at `http://localhost:8000`. FastAPI's interactive documentation is available at `http://localhost:8000/docs`.

### 3. PostgreSQL and Docker — `week3-A3-Containerize/`

This assignment moves the task API from SQLite to PostgreSQL. The API routes use a `TaskRepository` interface rather than issuing SQL directly. `PostgresTaskRepository` implements that interface using `psycopg2`, separating the API from its storage implementation.

The folder includes:

- FastAPI task CRUD routes and Pydantic input validation.
- A repository abstraction and its PostgreSQL implementation.
- A PostgreSQL 16 service definition in `docker-compose.yml`.
- A Dockerfile for building the API image (the supplied Compose file currently defines the PostgreSQL service and volume, not an API service).
- `init.sql` to create and seed the `tasks` table.
- `.env.example` as the environment-variable template.

**Run with Docker Compose**

```bash
cd week3-A3-Containerize

# Create a local .env file from the example.
# Windows PowerShell:
Copy-Item .env.example .env

# macOS / Linux:
cp .env.example .env

docker compose up -d
```

This starts the PostgreSQL service. Build/run the API image separately using the included `Dockerfile` after configuring its `DATABASE_URL` to reach your database. The PostgreSQL service is configured to use a named Docker volume (`pgdata`) so database data can persist when the container is stopped and started again. The API code in this folder listens on port `8000`.

Set the values in `.env` to match your local environment. Do not commit real credentials.

### 4. Authentication and protected routes — `week4-Auth-Login&protect/`

A Node.js/Express API that implements an authentication flow using Neon-hosted PostgreSQL as the database.

**Implemented routes**

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| `POST` | `/auth/signup` | Not required | Create a user account |
| `POST` | `/auth/login` | Not required | Verify credentials and issue access and refresh JWTs |
| `POST` | `/auth/logout` | Bearer token | Add the current access token to the in-memory blacklist |
| `GET` | `/protected/profile` | Bearer token | Return the authenticated user's profile |
| `GET` | `/protected/dashboard` | Bearer token | Return a protected dashboard response |
| `GET` | `/public/info` | Not required | Return public information |

The project uses:

- **Express** for HTTP routes and middleware.
- **PostgreSQL / NeonDB** for user records.
- **bcryptjs** to hash and verify passwords.
- **jsonwebtoken** to issue and verify JWTs.
- A reusable `verifyToken` middleware to protect routes.
- **Swagger UI / OpenAPI** for API documentation.

**Run locally**

```bash
cd week4-Auth-Login&protect
npm install
```

Create a `.env` file based on `.env.example` and configure:

- `DATABASE_URL` — your Neon PostgreSQL connection string.
- `JWT_SECRET` — a long, random secret.
- `PORT` — the server port (defaults to `3000`).

Run `schema.sql` against the database once, then start the server:

```bash
npm start
```

The API documentation is served at `http://localhost:3000/docs` when using the default port.

**Implementation note:** the logout blacklist is stored in process memory. It is suitable for this practice project, but it is cleared when the server restarts and is not shared between multiple server instances.

### 5. Polite web scraper — `week5-polite-scrapper/`

A scraper for [Books to Scrape](https://books.toscrape.com), a website intended for scraping practice. It is deliberately limited to the first three catalogue pages and the corresponding book detail pages.

For each book, the pipeline collects:

- Title and product URL.
- Price and original price text.
- Stock status and available quantity when shown.
- Star rating and original rating text.
- Description, if present.
- Source catalogue page and fetch timestamp.

**How the pipeline works**

1. `fetcher.py` downloads pages using an identifying User-Agent, a timeout, a minimum delay between live requests, and a local HTML cache.
2. `parser.py` uses Beautiful Soup to extract catalogue links, pagination links, and book details.
3. `schema.py` normalizes scraped values and validates records with Pydantic.
4. `main.py` coordinates catalogue discovery and extraction, removes duplicate product URLs, records failures, and writes a run report.

**Generated output**

Running the scraper creates these files in `output/`:

| File | Contents |
|---|---|
| `books.json` | Successfully extracted and validated book records |
| `errors.json` | Pages or records that could not be processed |
| `run-report.json` | Run duration, fetch/cache counts, and record/failure totals |

`output/books.sample.json` is a sample record. Generated output files are not committed.

**Run locally**

```bash
cd week5-polite-scrapper

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
python -m src.main
```

To exercise the failure-handling path by adding a deliberately invalid book URL:

```bash
python -m src.main --inject-broken-url
```

Run the parser tests:

```bash
pip install pytest
python -m pytest tests/ -v
```

**Scraping etiquette:** the implementation is scoped to the practice site, identifies itself, caches successful responses, waits between live requests, and does not retry responses such as `403` or `404`. Check the rules and permission for a site before adapting a scraper to it.

### 6. LLM-powered support triage API — `week6-AI-API/`

A FastAPI service that accepts one support message and returns a structured triage result. The model is used for one narrow classification task rather than an open-ended chat.

**Request**

```json
{
  "text": "I was charged twice this month"
}
```

The `text` field must contain between 1 and 2,000 characters.

**Response shape**

```json
{
  "category": "billing",
  "urgency": "normal",
  "confidence": 0.9,
  "reason": "The message reports a duplicate charge.",
  "fallback": false
}
```

The allowed categories are `billing`, `bug`, `feature`, and `other`. The allowed urgency values are `low`, `normal`, and `high`. Confidence is constrained to the range `0.0`–`1.0`. The `fallback` field indicates whether the deterministic kill-switch response was used.

**Reliability and safety features**

- A versioned system prompt in `prompts/triage-v1.md`.
- Pydantic validation of the model's structured response.
- Parsing support for JSON returned inside code fences or with surrounding text.
- One repair attempt when the model output is malformed or fails schema validation.
- Quarantine logging for output that remains invalid after repair.
- Timeouts and controlled retries for retryable upstream failures.
- Structured call logs containing prompt version, model, token usage when available, duration, and repair status.
- `LLM_STUB=1` to return a fixed schema-valid response without calling a model.
- `LLM_ENABLED=false` as a kill switch that returns a deterministic fallback.
- Eight labelled evaluation cases in `evals/cases.json`, including ambiguous inputs and a prompt-injection attempt.

**Provider configuration**

The `.env.example` documents two OpenAI-compatible provider options:

| Setting | OpenRouter | Ollama |
|---|---|---|
| `LLM_BASE_URL` | `https://openrouter.ai/api/v1` | `http://localhost:11434/v1/` |
| `LLM_API_KEY` | Your provider key | `ollama` |
| `LLM_MODEL` | `openrouter/free` | `gemma3:1b` |

Copy `.env.example` to `.env` and configure the provider values. Keep `.env` private.

**Run locally**

```bash
cd week6-AI-API

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn src.main:app --reload
```

The API runs at `http://localhost:8000`.

**Health check**

```bash
curl http://localhost:8000/health
```

**Triage request**

```bash
curl -X POST http://localhost:8000/triage \
  -H "Content-Type: application/json" \
  -d "{\"text\":\"I was charged twice this month\"}"
```

To run without making model calls, start the service in stub mode:

```bash
LLM_STUB=1 uvicorn src.main:app --reload
```

For a deterministic fallback instead of an LLM call, set `LLM_ENABLED=false`.

**Evaluation and tests**

Start the API, then run the evaluation script in another terminal:

```bash
python evals/run_eval.py --url http://localhost:8000
```

The repository also includes a local OpenAI-compatible mock server and route/pipeline tests. The project README records that a live-provider evaluation had not yet been run in the environment where it was documented.

### 7. Visual AI decision workflow builder — `week7-AI-Decision-Flow/`

A browser-based workflow editor for building and running decision flows. Each decision node sends a yes/no question to an LLM and follows the outgoing `YES` or `NO` edge based on the model's answer. A workflow ends when it reaches a terminal node.

**Main capabilities**

- Add and update decision and terminal nodes.
- Connect nodes with `YES` and `NO` edges.
- Choose a start node.
- Load a Support/Sales example workflow.
- Validate a graph before execution.
- Execute the workflow step by step through Inngest.
- View node execution states and the execution log in the UI.
- Export a workflow to JSON and import it again.
- Limit execution to 25 steps to guard against cycles.
- Ask the model for a strict `YES` or `NO` answer and make one repair attempt if the response is not recognized.

**Architecture**

| File | Responsibility |
|---|---|
| `app/graph.py` | Workflow nodes, edges, graph validation, and serialization |
| `app/executor.py` | Testable graph traversal logic, separate from Inngest |
| `app/llm.py` | OpenAI-compatible model call and YES/NO response handling |
| `app/inngest_client.py` | Inngest client and workflow execution function |
| `app/store.py` | In-memory workflow run status and step records |
| `app/ui_helpers.py` | Converts graph and run state into Cytoscape elements |
| `app/dash_app.py` | Dash workflow editor and callbacks |
| `app/server.py` | Flask server hosting the Dash UI and Inngest handler |

The implementation uses Dash and `dash-cytoscape` for the visual editor, Dash Bootstrap Components for UI elements, Flask for the server, and Inngest's Python SDK for workflow execution.

**Run locally**

```bash
cd week7-AI-Decision-Flow

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Create `.env` from `.env.example` and configure `LLM_API_KEY`, `LLM_MODEL`, and optionally `LLM_BASE_URL`.

Start the application:

```bash
python -m app.server
```

Open `http://localhost:8000`.

In a second terminal, start the Inngest development server:

```bash
npx inngest-cli@latest dev -u http://localhost:8000/api/inngest
```

The Inngest development dashboard is available at `http://localhost:8288`.

**Verification note:** the project includes tests for graph validation, traversal, model response handling, UI helper output, and Inngest function execution using a mock model server. Its folder README notes that a full live run through the Inngest development server with a real model provider was not yet performed in the documented environment.

---

## Technology stack

The repository uses the following technologies across its assignments:

- **Languages:** Python, JavaScript
- **API and backend frameworks:** FastAPI, Express, Flask
- **Databases:** SQLite, PostgreSQL, NeonDB
- **Database access:** `sqlite3`, `psycopg2`, Node.js `pg`
- **Validation:** Pydantic
- **Authentication:** JWT, bcryptjs
- **AI / LLM integration:** OpenAI SDK with OpenAI-compatible providers, prompt engineering, structured output validation
- **Web scraping:** Requests, Beautiful Soup
- **Workflow orchestration and visualization:** Inngest, Dash, dash-cytoscape
- **Containerization:** Docker, Docker Compose
- **API documentation:** Swagger UI, OpenAPI
- **Testing:** pytest and local mock servers

## General notes

- Each numbered folder is a separate assignment/application. Install dependencies and run commands from the relevant folder rather than from the repository root.
- Environment templates are provided as `.env.example` files where configuration is required. Create local `.env` files and never commit real API keys, database credentials, or JWT secrets.
- Some projects use local in-memory state for demonstration purposes. In particular, the Week 4 token blacklist and Week 7 run-status store are not persistent shared stores.
- The repository's individual project READMEs contain additional implementation notes and verification details.

## Author

**Muhammad Zaid Zia**

- GitHub: [@zaidzia46](https://github.com/zaidzia46)
