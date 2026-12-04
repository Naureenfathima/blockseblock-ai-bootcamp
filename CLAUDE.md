# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Course repository for a 12-feature AI engineering bootcamp (BlockseBlock): a domain-specific assistant built with FastAPI, using the fictional retailer Alpine Trail Co. as the running example. It is teaching material, so docstrings and comments are deliberately long and explanatory.

## Commands

Requires Python 3.11+ (run from the repo root unless noted).

```bash
python3.11 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then set LLM_PROVIDER and its key (default: groq)

# Run any feature; each solution/ is a standalone app that also serves ui/ at /
cd week-4-launch/feature-12-ship-it/solution && uvicorn main:app --reload --port 8000

# Offline tests (no API key or network LLM calls)
pytest tests/test_providers.py tests/test_tenant_isolation.py
pytest tests/test_providers.py::test_get_provider_raises_for_invalid_provider   # single test

# Smoke tests for the final app (needs a provider key set; a dummy value is enough)
python -m pytest week-4-launch/feature-12-ship-it/tests/test_smoke.py -v

# Live Groq check (real API call; run as a script)
python tests/test_groq_live.py

# Container (from week-4-launch/feature-12-ship-it/)
docker compose up --build
```

No linter, formatter or type checker is configured.

Server startup fails by design if the selected provider's required variables are missing (`shared/provider_check.py`).

## Architecture

### Feature folders and `shared/`

`week-*/feature-N-*/solution/main.py` is a cumulative FastAPI app: each feature carries forward all earlier endpoints. Apps add the repo root to `sys.path` and import from `shared/`, which holds nearly all the real logic. A change in `shared/` therefore affects every feature at once.

`starter/` is the same app with that week's logic stubbed with TODOs. The stubbed module is usually a local copy in `starter/` imported without the `shared.` prefix (`session_store`, `ingestion`, `vector_store`, `router`, `agent`, `planner`, `mcp_client` for features 3-9). Keep starters incomplete, and keep each starter, solution, feature README and the `shared/` counterpart consistent when changing behavior.

In the feature 9 starter only `main.py` uses the local `mcp_client`; the agent loop (`shared/agent.py`) always uses `shared/mcp_client.py`.

The folder names are the authoritative feature list. The 12-feature table in `README.md` uses an older numbering and titles.

`bonus/feature-13-agent-orchestration/` is standalone, with its own `shared/` directory added to `sys.path` next to the root one.

### LLM provider layer

Feature code calls only `shared/llm_client.py` (`call_llm`, `transcribe_audio`, `synthesize_speech`, `analyze_image`). Messages and tool schemas are OpenAI-style; each class in `shared/providers/` translates to its native format and returns a normalized `LLMResponse`. `providers/factory.py` selects the class per role (`llm`, `voice`, `vlm`) from `.env`, imports it lazily and caches it (`get_provider.cache_clear()` in tests). Adding a provider means a class, a factory branch, `_VALID_PROVIDERS`, settings fields and `.env.example`.

### Configuration

All settings belong in `shared/config.py` (`settings`); other files should not call `os.getenv()`.

### Request flow

- Smart chat: `router.classify_query` (a cheap LLM call) decides between direct answer, RAG and hybrid, then `vector_store.search` and generation.
- Agents: `shared/agent.py` holds `TOOLS_REGISTRY` (functions and schemas from `shared/tools.py`); `run_agent_with_mcp` merges these with tools from MCP stdio subprocesses listed in `mcp_client.SERVER_REGISTRY`. `planner.py` runs plan-and-execute as a background task tracked in `task_store.py`.

### State

Sessions, documents/chunks and tasks are in-memory and lost on restart. Only the Chroma vector store persists (`VECTOR_DB_PATH`, resolved against the repo root). Chroma uses its built-in all-MiniLM-L6-v2 embeddings; `EMBEDDING_MODEL` is not used by it.

Multi-tenancy (`ENABLE_MULTI_TENANT`, `X-Tenant-ID` header) requires every store call, including vector search, to pass `tenant_id`.

## Known issues

- In features 11 and 12, the rate-limited endpoints (`/api/chat`, `/api/chat/structured`, `.../agent/run`) return 500: `slowapi` requires the Starlette request parameter to be named `request`, but it is `http_request` and `request` is the body model.
- `llama-3.3-70b-versatile`, still the default in `config.py` and the CI workflow, returned 404 model-not-found from Groq in December 2026. `.env.example` uses `openai/gpt-oss-120b`, which answers in the app, but `tests/test_groq_live.py` fails with it (empty content and a JSON-mode 400).

- `feature-12-ship-it/tests/run_eval_ci.py` uses `parents[4]`, one level above the repo root, so running it as a script fails to import `shared`. It also reads `report.results` and `failure_reasons`, while `EvalReport` provides `cases` and `checks_failed`.
- `shared/eval_harness.py` reads `classification["intent"]`, which `classify_query` does not return.
- The container copies `solution/` to `/app`, where `main.py`'s `parents[3]` raises `IndexError`.
- The CI workflow and `.dockerignore` sit inside the feature 12 folder; GitHub reads workflows only from the root `.github/`, and Docker's build context is the repo root.
- `mcp_client.py` reads `ENABLE_DOMAIN_MCP_SERVER` with `os.getenv`, so setting it only in `.env` has no effect.
