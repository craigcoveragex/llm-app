# Agent Plan: Integrate NotebookLM with Claude Code

## Objective

Set up NotebookLM integration with Claude Code using the `notebooklm-py` package, which provides a ready-made Python SDK, CLI, and Claude Code skill for managing notebooks, sources, queries, and audio overviews.

---

## Quick Start (3 Steps)

### Step 1: Install

```bash
# Basic installation
pip install notebooklm-py

# With browser login support (required for first-time setup)
pip install "notebooklm-py[browser]"
playwright install chromium
```

### Step 2: Authenticate

```bash
# Opens a browser window — log into your Google/NotebookLM account
notebooklm login
```

### Step 3: Install Claude Code Skill

```bash
# Registers NotebookLM tools as a Claude Code skill
notebooklm skill install
```

That's it. Claude Code now has access to NotebookLM.

---

## What This Gives You

Once installed, Claude can:

- **Create and manage notebooks** — create, list, rename, delete
- **Add sources** — PDFs, Google Docs, Slides, URLs, YouTube links, raw text, audio files (up to 50 per notebook)
- **Query notebooks** — ask questions grounded in your sources with citation-backed answers
- **Generate Audio Overviews** — AI podcast-style discussions of your sources
- **Share notebooks** — with role-based access (owner/writer/reader)

---

## How It Works Under the Hood

The `notebooklm-py` package uses Playwright browser automation to authenticate with Google and then communicates with NotebookLM's internal APIs. The authentication session persists locally so you only need to log in once (re-auth when cookies expire).

### Architecture

```
Claude Code  →  notebooklm skill (MCP tools)  →  notebooklm-py SDK  →  NotebookLM web API
                                                        ↑
                                              Playwright browser auth
```

---

## Agent Instructions: Build a Custom MCP Wrapper (Optional)

If you want to extend beyond what `notebooklm-py` provides out of the box, or need tighter control, build a thin MCP server that wraps the SDK.

### Project Structure

```
skills/notebooklm-mcp/
├── pyproject.toml
├── README.md
├── src/
│   └── notebooklm_mcp/
│       ├── __init__.py
│       ├── server.py         # FastMCP server wrapping notebooklm-py
│       └── config.py         # Settings (env vars)
└── tests/
    └── test_server.py
```

### Dependencies

```toml
[project]
name = "notebooklm-mcp"
requires-python = ">=3.11"
dependencies = [
    "notebooklm-py[browser]",
    "fastmcp>=2.0",
]
```

### Implementation

```python
# src/notebooklm_mcp/server.py
from fastmcp import FastMCP

mcp = FastMCP("notebooklm")

@mcp.tool()
async def create_notebook(title: str) -> dict:
    """Create a new NotebookLM notebook."""
    # Use notebooklm-py SDK here

@mcp.tool()
async def add_source(notebook_id: str, source_url: str) -> dict:
    """Add a URL, YouTube link, or Google Drive doc as a source."""

@mcp.tool()
async def query_notebook(notebook_id: str, question: str) -> dict:
    """Ask a question grounded in notebook sources. Returns answer with citations."""

@mcp.tool()
async def generate_audio_overview(notebook_id: str) -> dict:
    """Generate an Audio Overview (AI podcast) from notebook sources."""

@mcp.tool()
async def list_notebooks() -> list[dict]:
    """List all notebooks in the account."""

@mcp.tool()
async def add_text_source(notebook_id: str, text: str, title: str) -> dict:
    """Add raw text as a notebook source."""

@mcp.tool()
async def upload_file_source(notebook_id: str, file_path: str) -> dict:
    """Upload a local file (PDF, etc.) as a notebook source."""

def main():
    mcp.run()
```

### Claude Code Config (if building custom)

```json
// ~/.claude/mcp_servers.json
{
  "notebooklm": {
    "command": "notebooklm-mcp"
  }
}
```

---

## Alternative: Enterprise API Path

If you have a Google Cloud organization with NotebookLM Enterprise, you can use the official Discovery Engine API instead of browser auth:

- **Endpoint:** `https://{LOCATION}-discoveryengine.googleapis.com/v1alpha/projects/{PROJECT}/locations/{LOCATION}/notebooks`
- **Auth:** `gcloud auth print-access-token` (OAuth 2.0)
- **Requirements:** GCP project + Gemini Enterprise license + NotebookLM Enterprise API enabled
- **SDK:** [dandye/notebooklm_sdk](https://github.com/dandye/notebooklm_sdk) provides a Python client + MCP server for Enterprise

The Enterprise API is more stable but currently in alpha with fewer features than the consumer web interface.

---

## Key References

- **notebooklm-py** — the package shown in the install steps (Python SDK + CLI + Claude Code skill)
- [jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli) — alternative MCP server using cookie-based auth
- [dandye/notebooklm_sdk](https://github.com/dandye/notebooklm_sdk) — Enterprise API MCP server
- [NotebookLM Enterprise API docs](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks)
- [FastMCP Python](https://github.com/jlowin/fastmcp) — MCP framework for custom extensions
- [MCP Protocol](https://modelcontextprotocol.io/) — Model Context Protocol specification

---

## Risk & Notes

| Risk | Mitigation |
|------|------------|
| `notebooklm-py` uses undocumented Google APIs — can break | Monitor for updates; pin working version; fall back to Enterprise API if available |
| Cookie/session expiry | Re-run `notebooklm login` when you get auth errors |
| Playwright/Chromium dependency is heavy | Only needed for first-time auth; after that, cached credentials are used |
| Google may rate-limit or flag automated access | Use for personal/research purposes; consider Enterprise API for production |

---

## Recommended Approach

1. **Start with `notebooklm-py`** — 3 commands and you're done
2. **If you need custom tools or workflows** — build the thin FastMCP wrapper on top of the SDK
3. **If you need production/enterprise stability** — use the Enterprise API path with `dandye/notebooklm_sdk`
