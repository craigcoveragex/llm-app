# Agent Plan: Build a NotebookLM MCP Server

## Objective

Build an MCP (Model Context Protocol) server that integrates with Google NotebookLM, enabling Claude (and other MCP-compatible AI clients) to programmatically manage notebooks, add sources, query content, and generate audio overviews.

---

## Architecture Decision: Dual-Path Integration

There are two ways to connect to NotebookLM. This server should support **both**, selected via configuration:

### Path A — NotebookLM Enterprise API (Recommended for production)
- Uses the official Google Cloud Discovery Engine REST API (alpha)
- Endpoint: `https://{LOCATION}-discoveryengine.googleapis.com/v1alpha/projects/{PROJECT}/locations/{LOCATION}/notebooks`
- Auth: OAuth 2.0 via Google Cloud IAM (`gcloud auth print-access-token`)
- Requires: Google Cloud project with NotebookLM Enterprise API enabled + Enterprise license
- Stable but limited feature set

### Path B — Consumer NotebookLM (Reverse-engineered, for personal use)
- Uses undocumented internal RPCs from the notebooklm.google.com web interface
- Auth: Browser cookie extraction via Chrome DevTools Protocol (CDP)
- Richer feature set but fragile — can break when Google deploys changes
- Reference implementation: [jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli)

---

## Tech Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | Python 3.11+ | Richest MCP ecosystem, FastMCP powers ~70% of MCP servers |
| MCP Framework | `fastmcp` (PyPI) | Decorator-based tool/resource definitions, auto-generates schemas from type hints |
| HTTP Client | `httpx` | Async support, required for Google API calls |
| Auth (Enterprise) | `google-auth` + `google-auth-httplib2` | Standard Google Cloud auth |
| Auth (Consumer) | CDP cookie extraction | Via `pychrome` or `websockets` for Chrome DevTools Protocol |
| Transport | stdio (default), Streamable HTTP (optional) | stdio for Claude Code local use; HTTP for remote deployments |

---

## Project Structure

```
skills/notebooklm-mcp/
├── pyproject.toml              # Project metadata, dependencies, entry point
├── README.md                   # Setup instructions and usage
├── src/
│   └── notebooklm_mcp/
│       ├── __init__.py
│       ├── server.py           # MCP server definition (FastMCP tools/resources)
│       ├── config.py           # Configuration management (env vars, settings)
│       ├── auth/
│       │   ├── __init__.py
│       │   ├── enterprise.py   # Google Cloud OAuth 2.0 authentication
│       │   └── consumer.py     # Browser cookie extraction (CDP-based)
│       ├── clients/
│       │   ├── __init__.py
│       │   ├── enterprise.py   # Enterprise Discovery Engine API client
│       │   └── consumer.py     # Reverse-engineered consumer API client
│       └── models.py           # Pydantic models for notebooks, sources, etc.
├── tests/
│   ├── __init__.py
│   ├── test_server.py
│   ├── test_enterprise_client.py
│   └── test_consumer_client.py
└── .env.example                # Example environment variables
```

---

## Implementation Plan

### Phase 1: Project Scaffolding

1. **Create `pyproject.toml`** with dependencies:
   - `fastmcp>=2.0`
   - `httpx`
   - `google-auth`
   - `pydantic`
   - `python-dotenv`
2. **Create `config.py`** — load settings from environment:
   - `NOTEBOOKLM_MODE`: `"enterprise"` or `"consumer"` (default: `"enterprise"`)
   - `GOOGLE_CLOUD_PROJECT`: GCP project number (enterprise mode)
   - `GOOGLE_CLOUD_LOCATION`: API location, e.g. `"us"` (enterprise mode)
   - `NOTEBOOKLM_AUTH_DIR`: Path to cookie auth dir (consumer mode, default: `~/.notebooklm-mcp/`)
3. **Create `models.py`** — Pydantic models:
   - `Notebook` (id, title, created_at, updated_at)
   - `Source` (id, name, type, notebook_id)
   - `AudioOverview` (id, status, url)
   - `QueryResponse` (answer, citations)
4. **Create `.env.example`** with documented variables

### Phase 2: Authentication Layer

5. **Implement `auth/enterprise.py`**:
   - Use `google.auth.default()` for Application Default Credentials
   - Provide `get_access_token()` method
   - Token refresh handled automatically by google-auth
6. **Implement `auth/consumer.py`**:
   - Load cookies from `~/.notebooklm-mcp/auth.json`
   - Provide a CLI command `notebooklm-auth` that:
     - Launches Chrome with a dedicated profile via CDP
     - Navigates to `notebooklm.google.com`
     - Waits for user to log in
     - Extracts cookies via `Network.getAllCookies`
     - Saves to `auth.json`
   - Extract CSRF token and session ID from cookies
   - Detect expired cookies (401/403) and prompt re-auth

### Phase 3: API Clients

7. **Implement `clients/enterprise.py`** — wraps Discovery Engine REST API:
   - `create_notebook(title: str) -> Notebook`
   - `get_notebook(notebook_id: str) -> Notebook`
   - `list_recent_notebooks(limit: int = 50) -> list[Notebook]`
   - `share_notebook(notebook_id: str, email: str, role: str)`
   - `add_sources(notebook_id: str, drive_resource_ids: list[str]) -> list[Source]`
   - `upload_file(notebook_id: str, file_path: str) -> Source`
   - `delete_sources(notebook_id: str, source_ids: list[str])`
   - `generate_audio_overview(notebook_id: str, language: str = "en") -> AudioOverview`
   - `delete_audio_overview(notebook_id: str, overview_id: str)`

8. **Implement `clients/consumer.py`** — wraps reverse-engineered RPCs:
   - All methods from enterprise client, plus:
   - `query_notebook(notebook_id: str, question: str) -> QueryResponse`
   - `list_all_notebooks() -> list[Notebook]`
   - `delete_notebook(notebook_id: str)`
   - `rename_notebook(notebook_id: str, new_title: str)`
   - `add_url_source(notebook_id: str, url: str) -> Source`
   - `add_text_source(notebook_id: str, text: str, title: str) -> Source`
   - Uses batch RPC format with hardcoded RPC IDs (reference: jacob-bd/notebooklm-mcp-cli `api_client.py`)

### Phase 4: MCP Server (Core)

9. **Implement `server.py`** — the FastMCP server with these tools:

   **Notebook Management Tools:**
   ```python
   @mcp.tool()
   async def create_notebook(title: str) -> dict:
       """Create a new NotebookLM notebook."""

   @mcp.tool()
   async def list_notebooks(limit: int = 50) -> list[dict]:
       """List recent NotebookLM notebooks."""

   @mcp.tool()
   async def get_notebook(notebook_id: str) -> dict:
       """Get details of a specific notebook."""

   @mcp.tool()
   async def delete_notebook(notebook_id: str) -> dict:
       """Delete a notebook. (Consumer mode only)"""

   @mcp.tool()
   async def share_notebook(notebook_id: str, email: str, role: str = "reader") -> dict:
       """Share a notebook with a collaborator. Roles: owner, writer, reader."""
   ```

   **Source Management Tools:**
   ```python
   @mcp.tool()
   async def add_drive_sources(notebook_id: str, resource_ids: list[str]) -> list[dict]:
       """Add Google Drive documents as sources to a notebook."""

   @mcp.tool()
   async def upload_file_source(notebook_id: str, file_path: str) -> dict:
       """Upload a local file as a source to a notebook."""

   @mcp.tool()
   async def add_url_source(notebook_id: str, url: str) -> dict:
       """Add a web URL as a source. (Consumer mode only)"""

   @mcp.tool()
   async def add_text_source(notebook_id: str, text: str, title: str) -> dict:
       """Add raw text as a source. (Consumer mode only)"""

   @mcp.tool()
   async def delete_sources(notebook_id: str, source_ids: list[str]) -> dict:
       """Remove sources from a notebook."""
   ```

   **Query Tools:**
   ```python
   @mcp.tool()
   async def query_notebook(notebook_id: str, question: str) -> dict:
       """Ask a question against notebook sources. Returns grounded answer with citations. (Consumer mode only)"""
   ```

   **Audio Overview Tools:**
   ```python
   @mcp.tool()
   async def generate_audio_overview(notebook_id: str, topic: str = "", language: str = "en") -> dict:
       """Generate an Audio Overview (AI podcast) for a notebook."""

   @mcp.tool()
   async def delete_audio_overview(notebook_id: str, overview_id: str) -> dict:
       """Delete an Audio Overview from a notebook."""
   ```

   **Resources (read-only data):**
   ```python
   @mcp.resource("notebooklm://notebooks")
   async def notebooks_list() -> str:
       """List all accessible notebooks."""

   @mcp.resource("notebooklm://notebooks/{notebook_id}/sources")
   async def notebook_sources(notebook_id: str) -> str:
       """List sources in a specific notebook."""
   ```

### Phase 5: Entry Point & Configuration

10. **Add entry point in `pyproject.toml`**:
    ```toml
    [project.scripts]
    notebooklm-mcp = "notebooklm_mcp.server:main"
    notebooklm-auth = "notebooklm_mcp.auth.consumer:cli_auth"
    ```

11. **Create `README.md`** with:
    - Prerequisites (Python 3.11+, Google Cloud project or Chrome browser)
    - Installation: `pip install -e .`
    - Configuration for both modes
    - Claude Code integration snippet for `~/.claude/mcp_servers.json`:
      ```json
      {
        "notebooklm": {
          "command": "notebooklm-mcp",
          "env": {
            "NOTEBOOKLM_MODE": "enterprise",
            "GOOGLE_CLOUD_PROJECT": "your-project-number",
            "GOOGLE_CLOUD_LOCATION": "us"
          }
        }
      }
      ```

### Phase 6: Testing

12. **Write unit tests** with mocked API responses:
    - Test tool registration and schema generation
    - Test enterprise client methods with mock HTTP responses
    - Test consumer client cookie parsing and RPC formatting
    - Test auth token refresh and expiry handling
13. **Write integration test script** for manual validation against real NotebookLM

---

## Claude Code Integration

Once built, add the server to Claude's MCP configuration:

**For Enterprise mode:**
```json
// ~/.claude/mcp_servers.json
{
  "notebooklm": {
    "command": "notebooklm-mcp",
    "env": {
      "NOTEBOOKLM_MODE": "enterprise",
      "GOOGLE_CLOUD_PROJECT": "123456789",
      "GOOGLE_CLOUD_LOCATION": "us"
    }
  }
}
```

**For Consumer mode:**
```json
{
  "notebooklm": {
    "command": "notebooklm-mcp",
    "env": {
      "NOTEBOOKLM_MODE": "consumer"
    }
  }
}
```

Then run `notebooklm-auth` once to authenticate via browser, and Claude will have access to all NotebookLM tools.

---

## Key References

- [MCP Protocol Docs](https://modelcontextprotocol.io/)
- [FastMCP Python SDK](https://github.com/jlowin/fastmcp)
- [NotebookLM Enterprise API - Notebooks](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks)
- [NotebookLM Enterprise API - Sources](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks-sources)
- [NotebookLM Enterprise API - Audio](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-audio-overview)
- [jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli) — reference for consumer API reverse engineering
- [dandye/notebooklm_sdk](https://github.com/dandye/notebooklm_sdk) — reference for Enterprise API + MCP
- [notebooklm-mcp-secure](https://github.com/Pantheon-Security/notebooklm-mcp-secure) — security-hardened reference

---

## Risk & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Consumer API breaks after Google deployment | High | Support both paths; prefer Enterprise API; pin known-working RPC IDs with version tracking |
| Enterprise API is alpha and limited | Medium | Supplement with consumer API for missing features (query, delete, rename) |
| Cookie expiry during long sessions | Medium | Detect 401/403 and surface clear re-auth instructions to the user |
| Rate limiting by Google | Medium | Add exponential backoff with jitter to all API calls |
| Security of stored cookies | High | Store in user-restricted file (0600 perms); warn users in docs; never log credentials |

---

## Build Order Summary

1. Scaffolding (pyproject.toml, config, models)
2. Enterprise auth + client
3. Consumer auth + client
4. MCP server with all tools
5. Entry points and docs
6. Tests
