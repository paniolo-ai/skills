---
name: paniolo-wiki-cloud
description: |
  Use Paniolo Wiki Cloud — the zero-install web editor (paniolo.ai/dashboard/wiki), Browser WebMCP (document.modelContext), and Remote MCP server (api.paniolo.ai/v1/wiki/mcp) over your own GitHub wiki repositories, with browser-local QMD search and the live Remote MCP-to-Browser RPC bridge. Use when connecting GitHub repos, connecting via OAuth 2.1 DCR or a 30-day Bearer token, calling any of the 20 Remote MCP or 18 WebMCP wiki tools, reviewing or merging wiki repository Pull Requests, ingesting HTTPS URLs into raw/, or configuring browser-local embeddings and reranking. Do NOT use for local CLI wiki validation or editorial schema rules (load paniolo-wiki instead).
license: MIT
metadata:
  version: 0.3.0
tags:
- wiki
- cloud
- mcp
- webmcp
- qmd
user-invocable: true
references: []
---

**Requires:** a Paniolo account (`https://paniolo.ai/login`), the `Paniolo Wiki` GitHub App installed on one or more wiki repositories, and either a web browser or an MCP-capable client.

# Paniolo Wiki Cloud

**Paniolo Wiki Cloud** is the zero-install hosted surface for GitHub-backed LLM wikis: a web editor at `https://paniolo.ai/dashboard/wiki`, **Browser WebMCP** (`document.modelContext`), and a **Remote MCP** endpoint at `https://api.paniolo.ai/v1/wiki/mcp`. Your Markdown lives in your own GitHub repositories (no cloud lock-in), and interactive search, embeddings, reranking, graph layout, and health scans run locally in your browser.

For wiki authoring discipline (page kinds, `raw/` provenance, `wiki/log.md` verbs, and local CLI validation), load `paniolo-wiki`.

## 1. Connect GitHub Repositories

1. Sign in at `https://paniolo.ai/login` (Google or GitHub OAuth) and open `https://paniolo.ai/dashboard/wiki`.
2. Click **Connect GitHub Repos** to install the **Paniolo Wiki** GitHub App on the repositories you want to manage.
3. GitHub redirects back with `?installation_id=...`, which claims per-account repository grants. Every read, write, and Remote MCP call is isolated to the signed-in account's grants.

## 2. Remote MCP Server (`https://api.paniolo.ai/v1/wiki/mcp`)

Use Remote MCP to let headless AI agents (Claude Desktop, Cursor, ChatGPT, Codex, Antigravity) read, search, scan, capture sources, and propose Pull Requests against your granted GitHub wikis without a local checkout.

### Option A: One-Click OAuth 2.1 (Dynamic Client Registration + PKCE)

Point any OAuth-capable MCP client (Claude Desktop, Cursor, ChatGPT) directly at `https://api.paniolo.ai/v1/wiki/mcp`. The server advertises standard MCP OAuth discovery and PKCE `S256`:

- **RFC 9728 Protected Resource Metadata:** `GET https://api.paniolo.ai/.well-known/oauth-protected-resource/v1/wiki/mcp` (and `/v1/wiki/mcp/.well-known/oauth-protected-resource`)
- **RFC 8414 Authorization Server Metadata:** `GET https://api.paniolo.ai/.well-known/oauth-authorization-server/v1/wiki/oauth`
- **RFC 7591 Dynamic Client Registration:** `POST https://api.paniolo.ai/v1/wiki/oauth/register`
- **Consent & Token Exchange:** Browser consent at `https://paniolo.ai/dashboard/wiki/oauth/authorize`, single-use PKCE `S256` code exchange at `POST https://api.paniolo.ai/v1/wiki/oauth/token`

### Option B: Scoped Bearer Token (30 Days)

1. In `https://paniolo.ai/dashboard/wiki`, open **Settings** → **Remote MCP Server & Browser WebMCP**.
2. Click **Generate Scoped MCP Bearer Token (30d)** (calls `POST /v1/wiki/mcp/token`, scopes: `wiki:read`, `wiki:capture`, `wiki:propose`; these tokens cannot merge).
3. Paste the generated config into your MCP client:

```json
{
  "mcpServers": {
    "paniolo-wiki": {
      "url": "https://api.paniolo.ai/v1/wiki/mcp",
      "headers": {
        "Authorization": "Bearer <your-scoped-token>"
      }
    }
  }
}
```

### Remote MCP Tool Catalog (20 Tools · JSON-RPC 2.0 · `2025-03-26`)

| Tool | Scope | Mode | Behavior |
| --- | --- | --- | --- |
| `paniolo_wiki_list_projects` | `wiki:read` | Server | Lists GitHub wiki repositories granted to the authenticated account. |
| `paniolo_wiki_list_pages` | `wiki:read` | Server | Lists Markdown files in a granted `(installation_id, owner, repo, branch, root)`. |
| `paniolo_wiki_read_page` | `wiki:read` | Server | Reads a commit-pinned Markdown file (`path`, `sha`, `content`). |
| `paniolo_wiki_search_keyword` | `wiki:read` | Server | Full-text GitHub Code Search merged with path/slug search in a granted repository. |
| `paniolo_wiki_semantic_search` | `wiki:read` | Browser Bridge | Routes to an open `/dashboard/wiki` tab for browser-local QMD embeddings + reranking (`mode: "browser_qmd"`). |
| `paniolo_wiki_scan_corpus` | `wiki:read` | Browser Bridge | Runs the full browser-local wiki health scan over all synced pages in the open tab (`mode: "browser_qmd"`). |
| `paniolo_wiki_related_pages` | `wiki:read` | Browser Bridge | Computes related pages and suggested `[[wikilinks]]` via the open tab's local index (`mode: "browser_qmd"`). |
| `paniolo_wiki_browser_stage_draft` | `wiki:propose` | Browser Bridge | Stages a proposed Markdown edit directly into the open tab's **Review Inbox** for human diff review. |
| `paniolo_wiki_validate` | `wiki:read` | Server | Validates proposed Markdown files against the commit-pinned repository tree (frontmatter, wikilinks, path safety). |
| `paniolo_wiki_capture_source` | `wiki:capture` | Server | SSRF-guarded live HTTPS fetch returning a provenance-stamped `raw/<domain>/<slug>.md` preview. |
| `paniolo_wiki_propose_change` | `wiki:propose` | Server | Opens a **GitHub Pull Request** with proposed file operations. Never merges or pushes directly to the default branch. |
| `paniolo_wiki_list_pull_requests` | `wiki:read` | Server | Lists up to 20 open Pull Requests (any author, forks excluded) with `head_sha` and mergeability; pass `number` for changed files and diffs. |
| `paniolo_wiki_merge_pull_request` | `wiki:merge` | Server | Merges one Pull Request at `expected_head_sha`; deletes the branch if Wiki Cloud opened it. |
| `paniolo_wiki_resolve_pull_request` | `wiki:merge` | Server | Merges the default branch into a Pull Request branch; returns conflicts to resolve, and keeps `wiki/log.md` entries added on both sides. |
| `paniolo_wiki_close_pull_request` | `wiki:merge` | Server | Closes one Pull Request without merging; keeps its branch. |
| `paniolo_wiki_current_context` | `wiki:read` | Server + Browser Bridge | Returns the open page and recent visits, falling back to server-side visit history. |
| `paniolo_wiki_page_history` | `wiki:read` | Server | Lists commit history for a wiki page. |
| `paniolo_wiki_open_page` | `wiki:read` | Browser Bridge | Navigates the open tab to a page, or returns a deep link. |
| `paniolo_wiki_bridge_status` | `wiki:read` | Browser Bridge | Reports whether a browser tab is connected and its local index state. |
| `paniolo_wiki_job_status` | `wiki:read` | Server | Inspects an account-bound wiki job status. |

**Remote MCP ↔ Browser RPC Bridge:** The four Browser Bridge tools deliver commands to your open `https://paniolo.ai/dashboard/wiki` tab over **Supabase Realtime WebSocket** (with automatic HTTP polling fallback) and return the browser's local compute result with zero server GPU cost. If no tab is open, they return `mode: "no_active_browser"` cleanly.

**Safety invariant:** Remote MCP agents never push directly to the default branch; `paniolo_wiki_propose_change` always creates a topic branch and Pull Request and never merges it.

### Merging, Resolving, and Closing Pull Requests (`wiki:merge`)

Merging is off by default. To allow it, connect with OAuth (Option A) and tick **Allow merging** on the consent screen; to change the choice, revoke the app and connect it again. A client with this permission can merge its own proposals, close Pull Requests, and push conflict-resolution commits to their branches. The server cannot tell whether you approved, so keep the client's approval prompts on for the merge, resolve, and close tools.

1. Call `paniolo_wiki_list_pull_requests`, then call it again with `number` and show the user the diff.
2. Merge only the Pull Requests the user asked for, passing the reviewed `head_sha` as `expected_head_sha`.
3. A refusal leaves the Pull Request open. On `head_moved`, review again. On `merge_conflict`, resolve it as below.

To resolve conflicts, call `paniolo_wiki_resolve_pull_request` without `resolutions`. On `needs_resolution`, write each file's full merged content, keeping both sides' changes unless the user says otherwise, and call again with the returned `base_sha` as `expected_base_sha`. Then have the user review the new diff before merging. Binary files and more than 10 files changed on both sides must be resolved locally or on GitHub.

Any author's Pull Request into the default branch can be listed or merged, except one from a fork. Branches that Wiki Cloud did not open follow the repository's "delete branch on merge" setting.

## 3. Browser WebMCP (`document.modelContext`)

When you open `https://paniolo.ai/dashboard/wiki` in a WebMCP-enabled browser (e.g., Chrome with `document.modelContext` or `paniolo browser launch`), the page automatically registers **18 live browser tools** and shows a `WebMCP: 18 tools` badge in the status bar:

- **Read & Navigate:** `paniolo_wiki_current_context`, `paniolo_wiki_list_pages`, `paniolo_wiki_read_page`, `paniolo_wiki_find_pages`, `paniolo_wiki_search_contents`, `paniolo_wiki_scan_corpus`, `paniolo_wiki_related_pages`, `paniolo_wiki_job_status`, `paniolo_wiki_semantic_search`, `paniolo_wiki_page_history`, `paniolo_wiki_capture_source`, `paniolo_wiki_open_page`.
- **Pull Requests:** `paniolo_wiki_list_pull_requests` reads; `paniolo_wiki_merge_pull_request`, `paniolo_wiki_resolve_pull_request`, and `paniolo_wiki_close_pull_request` queue requests in the **Pull Requests** tab for you to approve (resolve without resolutions only previews conflicts).
- **Stage & Propose:** `paniolo_wiki_stage_draft` (updates the active editor buffer) and `paniolo_wiki_propose_change` (queues a diff into the visible **Review Inbox** — requires explicit human approval before committing or opening a PR).

## 4. Web Editor & Browser-Local QMD

All editing, search, and health checks run in the browser against your synced GitHub pages (cached per-account in IndexedDB):

- **Editing & Publishing:** Obsidian-style CodeMirror 6 Live Preview, `[[wikilink]]` autocomplete across all project wikis, **Direct to default branch** vs. **Open Pull Request** toggle, structured **+ New Page** modal (canonical kind prefixes + slug collision check), and atomic **Page Ops** (Rename with automatic `[[wikilink]]` rewriting, Archive to `raw/wiki-archive/`, Delete with backlink guard).
- **Navigation & Health:** **Command Palette** (`Ctrl/Cmd+P`), **Find Pages** (`Ctrl/Cmd+K`), **Scan** tab, **Graph** tab, **Page Stats** modal, **Backlinks**, **Related Pages & Suggested Links** (whole page or editor selection, with 1-click `+ Link`), and **Ingest URL** (SSRF-guarded `raw/` snapshot + `sources:` attachment).
- **Browser-Local QMD Presets:**
  - **Lexical + Fuzzy (0 MB, default):** Instant offline BM25 + typo-tolerant fuzzy search.
  - **Lite (~56 MB · WebGPU/WASM):** Local ONNX `bge-small-en-v1.5` embeddings + `ms-marco-MiniLM-L-6-v2` cross-encoder reranking.
  - **QMD Parity (~310 MB · Desktop WebGPU):** Local ONNX `embeddinggemma-300m` embeddings + `bge-reranker-base` cross-encoder reranking (auto-falls back to Lite/WASM on mobile or non-WebGPU devices).

---

*This skill is brought to you by [Paniolo.ai](https://paniolo.ai).*
