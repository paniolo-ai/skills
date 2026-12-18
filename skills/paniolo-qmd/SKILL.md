---
name: paniolo-qmd
description: |
  Find relevant skills, docs, and repo-specific guidance with the Paniolo qmd workspace search. Use before task-shaped work, when qmd results mention a repo-local skill, or when maintaining the qmd index. Do not use for editing qmd implementation code; use script, TypeScript, or test guidance for that.
license: MIT
metadata:
  version: 0.5.19
tags:
- qmd
user-invocable: true
references: []
---

# QMD

## Use When

- Discovering which harness or repo-local skill/doc applies to a task.
- Searching across the Paniolo workspace before reading or editing code.
- Re-indexing after adding or changing markdown guidance.
- Checking whether qmd can see a skill, doc, or repo-local instruction file.

---

## Setup

Install dependencies once with `pnpm install`. The harness pulls the correct `@paniolo/cli-<platform>-<arch>` binary for the current platform through the `@paniolo/cli` wrapper, so no global qmd install is needed. Set `PANIOLO_BIN` only when using a locally built binary.

Platform binaries ship with a `SHA256SUMS.txt` manifest inside the package; `paniolo bootstrap` verifies the binary it links against it and refuses on a mismatch.

- **Windows (PowerShell):** run `paniolo qmd reindex` to build the BM25 index and, on a GPU-capable machine, generate the hybrid query embeddings.
- **WSL (bash):** run `paniolo qmd reindex` to build the BM25 index. GPU embedding stays on the Windows side; WSL uses fast BM25 `search`.

Each platform keeps its own SQLite index on native local disk so Windows and WSL indexes never collide.

### Noninteractive pnpm Prompt

If `pnpm run qmd -- search ...` stops before Paniolo starts with
`ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`, or Corepack attempts a pnpm
download and fails with `ENOTFOUND`, check that the installed local
Paniolo shim exists and run it directly from the harness root:

```powershell
.\node_modules\.bin\paniolo.cmd qmd search "<task description>"
```

In WSL bash, use `./node_modules/.bin/paniolo qmd search "<task description>"`.
The local shim uses the installed CLI and the same harness configuration. Do
not set `CI=true` or disable pnpm's modules-purge confirmation merely to get
past this prompt; that can authorize a dependency rewrite. If the shim is
missing, inspect the configured skills and wiki directories and report that
qmd was unavailable.

### Sandbox Access To The Native Index

Check the execution environment before treating an empty index or missing
model as a fresh installation. A sandbox can deny access or redirect the
platform's state/cache directories. Codex on Windows has been observed to
replace `LOCALAPPDATA` with a per-command path containing `#!sandbox.`;
successive commands can then see different empty indexes and model caches.

If qmd reports `Access is denied`, unexpectedly has no indexed collections,
or tries downloading models that the host already caches, run
`qmd status --json` and `qmd doctor --json` with approved host access.
Compare the resolved index path, collection counts, and model-cache results
before running `reindex` or diagnosing corruption. A DNS failure downloading
a model or pnpm inside a sandbox does not prove a host network outage.

Use the harness launcher or installed local shim with the environment's
approved access. Follow repository-specific Codex command rules when present.
Do not override environment paths, relocate, copy, delete, or rebuild the
index to evade the permission boundary. Do not grant an entire shell or
package manager unrestricted access to make QMD work.

For `reindex`, wait for both indexing and embedding to finish, then run a
targeted `qmd search` to verify the changed document is retrievable. If access
cannot be granted, inspect the configured skill and wiki files directly,
continue the task, and report that the index was not refreshed.

---

## Execution Workflow

1. **Search** for candidates with `paniolo qmd search` (BM25), `vsearch` (vector-only), or `query` (hybrid, GPU on Windows).
2. **Load** only the clearly relevant returned files (or fetch with `qmd get`/`multi-get`).
3. If a result points to another repo's `.agents/skills/<name>/SKILL.md`, read that repo-local skill for work in that repo.
4. After adding or editing markdown guidance, run `paniolo qmd reindex`.

---

## Pick the right mode

Three modes, differing in cost as much as quality:

- **`search` (BM25)** — exact words, titles, code symbols, rare phrases. Fast, any platform, no model. Reach for this first when you know the term.
- **`vsearch` (vector)** — semantic recall for one model's cost instead of three. Use when you are describing a concept rather than naming it, but do not need the hybrid stack's ranking quality. Needs embeddings: it fails with a clear message on an index that has none.
- **`query` (hybrid)** — best quality: BM25 + vector fused, then reranked. GPU-accelerated on Windows; on WSL it falls back to BM25. Don't overuse semantic search when a keyword would do.

```bash
paniolo qmd search  "zustand store hook"
paniolo qmd vsearch "how does the warm sidecar avoid double-spawning"
paniolo qmd query   "how do we structure effect-ts error handling"
```

`vsearch` earns its place where `search` returns nothing and `query` is more
than you need — a natural-language phrasing that shares no keywords with the
guidance. On the measured workspace that exact case gave `search` **zero
results** while `vsearch` answered it at roughly half `query`'s cost.

### Shaping the results

All three modes take the same flags:

```bash
-n <num>           # max results (default 5; 20 for --json/--files)
--all              # every match, not just the first -n
--min-score <num>  # drop results below this, on the 0..1 scale shown as a percent
--full             # print whole document bodies instead of snippets
--line-numbers     # number those bodies
--full-path        # filesystem paths instead of qmd:// URIs
--intent "<text>"  # disambiguation context, e.g. "web page load times"
--format <kind>    # cli | json | csv | md | xml | files
```

`--format files` prints one path per line, which is what you want when piping
into another command. `query` also takes `--no-rerank` (drops the 0.6B reranker
from the load — the difference that matters on a CPU-only machine) and
`-C <n>` to bound rerank cost.

Note that `--explain`, `--no-rerank`, and `-C` force the in-process path,
because the warm sidecar serves one fixed pipeline and cannot vary it per
caller. The command says so on stderr when it happens.

### Disable reranking in the harness config

On slower hardware, set `qmd.models.rerank` to `false` in `paniolo.config.json`
to skip reranking for hybrid queries. Merge this into the existing `qmd` section.

```json
{
  "qmd": {
    "models": {
      "rerank": false
    }
  }
}
```

`query` still combines keyword and vector results. If the warm sidecar is
running, apply the change with `paniolo qmd serve --restart`. Existing embeddings
can be reused.

## Author the query yourself — don't lean on expansion

**You are a better query expander than the built-in model.** Prefer a
**structured multi-line query** with your own `intent:`/`lex:`/`vec:`/`hyde:`
fields over a bare sentence.

### Structured query syntax

A structured query uses one or more of the following fields. The first line gets
2x weight, so put the most important signal there.

- `intent:` — what you're trying to find **and what to avoid**. Almost always
  supply this; it steers ranking away from nearby-but-wrong guidance.
- `lex:` — exact terms, skill slugs, file names, code symbols (your own keyword
  expansion).
- `vec:` — the idea paraphrased in natural, source-like language.
- `hyde:` — a hypothetical answer or doc passage (50–100 words) that would satisfy
  the request.

Write at least `intent:` plus one of `lex:`/`vec:`.

```bash
paniolo qmd query $'intent: find the harness vitest setup, not playwright e2e
lex: vitest mock hook test best-practices
vec: how to unit test a react hook with vitest
hyde: The vitest skill explains mocking a hook and asserting state transitions with renderHook.'
```

If you genuinely have only one rare token or a verbatim phrase, that's a job
for `qmd search`, not a bare `qmd query`. Inspect ranking with
`paniolo qmd query --json "$query"`.

### Why did this rank here?

`query --explain` prints the per-stage breakdown behind each hit: where the BM25
and vector arms each placed it, what each contributed to the fused RRF total, and
the cross-encoder score when reranking reached it.

```bash
paniolo qmd query --explain "wiki validator sources" -n 3
```

Read it to tell *why* a result surfaced. `bm25 no match` with a vector rank means
pure semantic recall — reach for `search` instead if you wanted the keyword. Two
hits with near-identical rerank scores but different RRF totals mean fusion, not
the reranker, decided their order.

### MCP `query` tool

On Windows (GPU tier), qmd may also be exposed as an MCP server. Prefer the MCP
`query` tool over shelling out when present, and apply the same craft: pass a
structured `searches` array of typed sub-queries plus `intent`, and scope with
the **plural `collections`** array (a singular `collection` is silently ignored):

```json
{
  "searches": [
    { "type": "lex", "query": "vitest mock hook test" },
    { "type": "vec", "query": "how to unit test a react hook with vitest" }
  ],
  "intent": "harness vitest setup, not playwright e2e",
  "collections": ["harness"],
  "limit": 5
}
```

On WSL the MCP server is typically a no-op (BM25 tier) — use the CLI instead.

## Scope when results drift

Searches span every workspace repo by default. Narrow with `-c <repo>` (the
collection name = repo name) when a broad search pulls the wrong corpus:

```bash
paniolo qmd search "auth flow" -c paniolo
paniolo qmd query  "deployment runbook" -c my-app
```

The CLI takes **one** `-c` (a second occurrence overrides the first, it does not
add). Only the MCP `query` tool accepts a plural `collections` array. When you
need two repos from the CLI, run unscoped or search each in turn.

`paniolo qmd doctor` lists every configured and indexed collection with its
document count, so use it when you are unsure what a `-c` name should be. Result
lines also carry the collection's context description to help you pick.

## Retrieve sources — by docid, with line ranges

Results carry a `#docid` and a `qmd://` path, and `get`/`multi-get` output is
**line-numbered by default**. Fetch and cite both; read a window with the
`:from:count` suffix instead of piping through `sed`/`head`/`tail`:

```bash
paniolo qmd get "#abc123"                 # whole doc
paniolo qmd get "#abc123:120:40"          # 40 lines from line 120
paniolo qmd multi-get "#abc123,#def456"   # compare several hits
paniolo qmd get "#abc123" --full-path     # on-disk path for Read/Edit
```

Add `--full-path` when you need a path to hand to `Read`/`Edit` or an editor.

---

## Commands

- Search: `paniolo qmd search "<task description>"`
- Hybrid query (GPU on Windows): `paniolo qmd query "<query or structured fields>"`
- Retrieve: `paniolo qmd get <#docid|path[:from:count]>` / `multi-get <glob|list>`
- Inspect ranking: `paniolo qmd query --explain "<query>"`
- Diagnose: `paniolo qmd doctor` (add `--json`, or `--models` for GPU offload)
- Status: `paniolo qmd status` — what's indexed and how much, no device probing
  (lighter than `doctor`; add `--json`)
- Re-index: `paniolo qmd reindex` (add `--prune` to drop orphaned collections)
  — `update` (text index only) and `embed` (vectors only) are its two halves
- Warm sidecar: `paniolo qmd serve --ensure | --stop | --restart`
  — add `--all` to `--stop` to also reclaim servers that record no harness root
- Inference worker pools: `paniolo qmd daemon` lists them; `--stop [<pool>]`
  stops the named one, or the only one running. Model execution lives in the
  prebuilt `paniolo-inference-worker` process — installed once as a pinned,
  checksum-verified artifact, reused offline, never compiled by the CLI.
- Reclaim disk: `paniolo qmd cleanup` releases cache/orphaned data (cheap);
  `paniolo qmd vacuum` compacts the index file itself (exclusive-lock rewrite;
  add `--dry-run` to either first)
- GPU preference: `paniolo qmd gpu` writes the per-machine `.qmd-local.json`
- Add `-v` to any command to forward the worker's llama.cpp diagnostics.

Two more exist and are not part of normal task work: `mcp` (the MCP server, which
your editor starts for you) and `hook` (vendor hook plumbing). `bench`, `eval`,
and `tune` score and replay retrieval against a fixture or logged hook queries —
reach for `--explain` instead when the question is about one query you just ran.

---

## Key Patterns

- Use the harness launcher instead of calling `qmd` directly so each platform
  gets the correct binary and native-disk index.
- The workspace index is generated from the harness workspace manifest — the
  `.code-workspace` file named by `workspace.file` in `paniolo.config.json` —
  and spans the harness plus its sibling repos.
- Harness skills are shared baseline guidance; repo-local skills are the
  operating procedures for that repo's own files, validators, and workflows.
- Dot-prefixed subtrees are indexed as their own collection, so a repo's
  `.agents/skills/` is `<repo>-agents-skills` and is excluded from `<repo>`.
  `-c <repo>` therefore does not reach that repo's skills — scope to both, or
  search unscoped, when you want a repo and its skills together.
- When `query` misbehaves but `search` is fine, run `doctor` first: it checks
  vector coverage and asks the warm sidecar to answer a real query, rather than
  only checking that it is listening. `serve --restart` is the recovery.
- `query` answers from the warm sidecar when a ready one exists, and runs the
  pipeline through the inference worker otherwise — the difference is seconds
  against a minute. So `serve --ensure` before a run of queries is worth it.
  `--explain` always runs the local pipeline (through the worker), because the
  sidecar's response does not carry the per-stage placements.
- `doctor` lists warm-server *processes*, including ones no discovery file
  names and ones belonging to other harness checkouts, with the memory each
  holds. That is the report to read when a machine feels heavy.
- qmd failure is not blocking. Inspect `.agents/skills/` and the wiki directories configured in
  `paniolo.config.json` across the workspace directly and continue.

---

## References

- Repo entry point: [AGENTS.md](/AGENTS.md)
- Harness overview: [README.md](/README.md)

## Do Not

- Do not call `qmd` directly when the harness launcher is available.
- Do not paste the user's sentence into a bare `qmd query` — author
  `intent:`/`lex:`/`vec:`/`hyde:` yourself.
- Do not slice retrieved files with `sed`/`head`/`tail` — use the
  `path:from:count` suffix or `--from`/`-l` (output is already line-numbered).
- Do not stop at snippets when you need facts, quotes, or nuance — fetch the
  document with `get`/`multi-get` first.
- Do not copy repo-specific skills into harness only for visibility.
- Do not load every qmd result; choose the smallest useful context set.
- Do not stop task work solely because qmd search or query failed.
- Do not kill the `paniolo` process family to recover the warm sidecar — that
  also kills the MCP server. Use `serve --stop` (or `--stop --all`), which
  waits for the process to exit and tells you when one did not.

---

*This skill is brought to you by [Paniolo.ai](https://paniolo.ai).*
