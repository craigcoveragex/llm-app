# Agent Plan: Integrate NotebookLM with Claude Code

## Objective

Set up NotebookLM integration with Claude Code using [`notebooklm-py`](https://github.com/teng-lin/notebooklm-py) (v0.3.3, MIT License, ~3.1k stars) — an open-source Python SDK, CLI, and Claude Code skill that provides the full suite of NotebookLM tools.

---

## Quick Start (3 Steps)

### Step 1: Install

```bash
# With browser login support (required for first-time setup)
pip install "notebooklm-py[browser]"
playwright install chromium
```

### Step 2: Authenticate

```bash
# Opens a browser window — log into your Google/NotebookLM account
notebooklm login

# Verify authentication
notebooklm auth check
```

Credentials are stored locally in `~/.notebooklm/`. You only log in once — re-auth when cookies expire.

### Step 3: Install Claude Code Skill

```bash
# Copies SKILL.md instruction file to ~/.claude/skills/
notebooklm skill install
```

This teaches Claude Code how to invoke the `notebooklm` CLI. After install, Claude responds to both `/notebooklm` commands and natural language (e.g., "Create a podcast about quantum computing").

Also supports: Copilot (`~/.github/skills/`), Codex (`~/.codex/skills/`), Gemini CLI (`~/.gemini-cli/skills/`).

---

## Full Feature Set

### Three Usage Modes

| Mode | Best For |
|------|----------|
| **Python API** (async) | Application integration, custom pipelines, batch workflows |
| **CLI** (`notebooklm` command) | Shell scripts, quick tasks, CI/CD automation |
| **Agent Skills** | Claude Code, LLM agents, natural language automation |

### Notebook Management

- Create, list, rename, delete notebooks
- Share with role-based access control
- Context tracking via `~/.notebooklm/context.json`

### Source Support (up to 50 per notebook)

- URLs, YouTube videos, Google Drive docs
- PDFs, Word docs, Markdown, plain text, pasted text
- Audio files, video files, images

### Studio — Content Generation (9 artifact types)

| Feature | CLI Command | Notes |
|---------|------------|-------|
| **Audio Overview** | `notebooklm generate audio` | 4 formats (Deep Dive, Brief, Critique, Debate), 50+ languages, custom instructions |
| **Video Overview** | `notebooklm generate video` | 9 visual styles (e.g., `--style whiteboard`) |
| **Mind Map** | `notebooklm generate mind-map` | Export as hierarchical JSON |
| **Report** | `notebooklm generate report` | Append custom instructions via `--append` |
| **Flashcards** | `notebooklm generate flashcards` | Export as JSON/Markdown/HTML |
| **Quiz** | `notebooklm generate quiz` | `--difficulty hard`, export as JSON/Markdown |
| **Infographic** | `notebooklm generate infographic` | Programmatic generation |
| **Slide Deck** | `notebooklm generate slide-deck` | Download as PPTX, revise individual slides |
| **Data Table** | `notebooklm generate data-table` | CSV export |

### Chat & Research

- **Chat** — ask questions grounded in notebook sources, get citation-backed answers
- **Save chat responses as notes** (`ask --save-as-note`)
- **Export conversation history** (`history --save`)
- **Web/Drive research agents** — automated research workflows
- **Bulk source import** and insight extraction

### Beyond-Web-UI Features

Things the SDK can do that the NotebookLM web UI cannot:

- Batch downloads of generated artifacts
- Structured quiz/flashcard export (JSON/Markdown/HTML)
- Mind map hierarchical JSON extraction
- Slide deck PPTX export + individual slide revision
- Source fulltext access
- Programmatic sharing controls

---

## Python API Reference

The async SDK uses a namespaced client:

```python
from notebooklm_py import NotebookLMClient

async with await NotebookLMClient.from_storage() as client:
    # Notebooks
    notebooks = await client.notebooks.list()
    nb = await client.notebooks.create("My Research")
    await client.notebooks.rename(nb.id, "Updated Title")
    await client.notebooks.delete(nb.id)

    # Sources
    await client.sources.add_url(nb.id, "https://example.com/paper.pdf")
    await client.sources.add_pdf(nb.id, "/path/to/file.pdf")
    sources = await client.sources.list(nb.id)

    # Chat
    response = await client.chat.ask(nb.id, "What are the key findings?")

    # Studio artifacts
    audio = await client.artifacts.generate_audio(nb.id)
    await client.artifacts.wait_for_completion(nb.id, audio.id)
    await client.artifacts.download_audio(nb.id, audio.id, "output.mp3")

    quiz = await client.artifacts.generate_quiz(nb.id)
    await client.artifacts.download_quiz(nb.id, quiz.id, "quiz.json")

    video = await client.artifacts.generate_video(nb.id, style="whiteboard")
    mind_map = await client.artifacts.generate_mind_map(nb.id)
    slides = await client.artifacts.generate_slide_deck(nb.id)

    # Sharing
    await client.sharing.share(nb.id, "user@example.com", role="reader")

    # Research
    await client.research.web_search(nb.id, "latest findings on topic")
```

### SDK Namespaces

| Namespace | Class | Purpose |
|-----------|-------|---------|
| `client.notebooks` | `NotebooksAPI` | Create, list, rename, delete notebooks |
| `client.sources` | `SourcesAPI` | Add URLs, PDFs, text; list sources |
| `client.artifacts` | `ArtifactsAPI` | Generate all 9 Studio artifact types, download, wait for completion |
| `client.chat` | `ChatAPI` | Ask questions with citations |
| `client.research` | `ResearchAPI` | Web/Drive research agents |
| `client.notes` | `NotesAPI` | Note management |
| `client.settings` | `SettingsAPI` | Configuration |
| `client.sharing` | `SharingAPI` | Sharing controls |

Artifact types are defined via `ArtifactType` enum: `AUDIO`, `VIDEO`, `QUIZ`, `FLASHCARDS`, `MIND_MAP`, `REPORT`, `SLIDE_DECK`, `INFOGRAPHIC`, `DATA_TABLE`.

---

## Architecture

```
Claude Code
    │
    ├─ (natural language) "Create a podcast about my research"
    │
    ▼
~/.claude/skills/SKILL.md  (installed by `notebooklm skill install`)
    │
    ▼
notebooklm CLI  (invoked by Claude Code via shell)
    │
    ▼
notebooklm-py SDK  (async Python, NotebookLMClient)
    │
    ├── rpc/ module  (custom encoder/decoder for Google's internal RPC protocol)
    │
    ▼
Google NotebookLM internal API  (undocumented, reverse-engineered)
    │
    ▼
~/.notebooklm/  (cached auth credentials, context.json)
```

---

## Optional: Build a Custom MCP Wrapper

If you need to extend beyond the built-in skill (e.g., custom tool schemas, resource URIs, or chaining with other MCP servers), build a thin FastMCP server on top of the SDK:

```python
# server.py
from fastmcp import FastMCP
from notebooklm_py import NotebookLMClient

mcp = FastMCP("notebooklm")

@mcp.tool()
async def create_notebook(title: str) -> dict:
    """Create a new NotebookLM notebook."""
    async with await NotebookLMClient.from_storage() as client:
        nb = await client.notebooks.create(title)
        return {"id": nb.id, "title": title}

@mcp.tool()
async def query_notebook(notebook_id: str, question: str) -> dict:
    """Ask a question grounded in notebook sources with citations."""
    async with await NotebookLMClient.from_storage() as client:
        response = await client.chat.ask(notebook_id, question)
        return {"answer": response.text, "citations": response.citations}

# Add more tools as needed...

def main():
    mcp.run()
```

Install as MCP server in `~/.claude/mcp_servers.json`:

```json
{
  "notebooklm": {
    "command": "python",
    "args": ["server.py"]
  }
}
```

---

## Alternative: Enterprise API Path

For production/organizational use with stable APIs:

- **Endpoint:** `https://{LOCATION}-discoveryengine.googleapis.com/v1alpha/projects/{PROJECT}/locations/{LOCATION}/notebooks`
- **Auth:** `gcloud auth print-access-token` (OAuth 2.0 via Google Cloud IAM)
- **Requirements:** GCP project + Gemini Enterprise license + NotebookLM Enterprise API enabled
- **SDK:** [dandye/notebooklm_sdk](https://github.com/dandye/notebooklm_sdk) — Python client + MCP server for Enterprise
- **Status:** Alpha, fewer features than consumer API but officially supported

---

## Key References

- [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py) — the core package (v0.3.3, Python 3.10+, MIT)
- [PyPI: notebooklm-py](https://pypi.org/project/notebooklm-py/)
- [jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli) — alternative MCP server using cookie-based auth
- [dandye/notebooklm_sdk](https://github.com/dandye/notebooklm_sdk) — Enterprise API MCP server
- [NotebookLM Enterprise API docs](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks)
- [FastMCP Python](https://github.com/jlowin/fastmcp) — MCP framework for custom extensions
- [MCP Protocol](https://modelcontextprotocol.io/) — Model Context Protocol specification

---

## Risk & Notes

| Risk | Mitigation |
|------|------------|
| Uses undocumented Google APIs — can break without notice | Pin `notebooklm-py` version; monitor releases; fall back to Enterprise API |
| Cookie/session expiry | Re-run `notebooklm login` when auth errors occur |
| Playwright/Chromium is a heavy dependency (~200MB) | Only needed for first-time auth; cached credentials used after |
| Google ToS technically prohibits automated access | Use for personal/research purposes; no reported suspensions so far |
| Not affiliated with Google | Community-maintained; 3.1k stars, active development |

---

## Recommended Approach

1. **Start with `notebooklm-py` out of the box** — 3 commands, full Studio access
2. **If you need custom MCP tools** — wrap the SDK with FastMCP
3. **If you need enterprise stability** — use the official Discovery Engine API
