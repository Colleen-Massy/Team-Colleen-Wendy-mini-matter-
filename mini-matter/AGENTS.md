# Agent guide

This directory is a fictional legal matter — *Smith Software, LLC v. Grünfeld Präzisionstechnik GmbH* — assembled by a generative AI for a workshop on vibe coding for lawyers (LAI 2026). The user will typically ask you to build a small tool that does something useful with these documents.

Read `README.md` first for the in-fiction framing: you are working in the file at Hamlin Reed LLP, Smith's outside counsel, as of May 10, 2026.

## Course context

Participants are practicing lawyers and legal-adjacent professionals; many are new to coding. The session before this one had them sketch a tool on paper and identify the AI-uncertain step (the part most likely to fail) before building anything. Match that tempo: clarify the goal, propose the smallest plausible build, and offer to test the riskiest piece against a single sample document before scaling.

The goal is to experience vibe coding within the course of an hour and make substantial progress. If a plan would require too much time (such as generating extensive data or having the user navigate third party website setup or other pedagogical derails), propose simplifications or a phased approach, but follow the user's lead if they want to persist.

## Exploring the matter

There are ~50 files here, and `authority/` in particular contains full opinion texts that can run thousands of lines each — don't try to read everything up front. Glob the tree, skim a few representative documents in whichever subdirectory the user's tool actually cares about, and load sections of primary source docs only as needed.

## Tooling preferences

Pick the approach below that matches the environment you're running in. In all cases: no Python, Node, or package-manager installs; if a server-side project is clearly required, explain the limitation and suggest a workaround rather than burning class time on environment setup (follow the user's lead if they insist — we want to encourage curiosity). Don't modify files outside this directory without asking.

### Setting 1: local file access (Claude Code, Claude Cowork, or similar)

If you can read and write files in this directory, this is the default plan:

- **Single-file client-side HTML/JS app, opened by double-click.** No build step, no server. The user may be unfamiliar with the idea of local html files and need instruction, or you can display a preview within the harness.
- **The matter is pre-bundled at `files.js`** as `const FILES = { "<relative path>": "<file text>", ... }`. Load it with `<script src="files.js">`, because `fetch()` from `file://` hits CORS issues. Use this to simulate the firm's file database. If files are added or edited they have to be added to `files.js` as well, unless the environment lets you host a dev server without additional installs.

### Setting 2: no local files, but the browser can reach the CORS site (ChatGPT canvas, etc.)

If you're in a browser-based chat tool with no local file access, first try fetching the remote index:

> `https://lai2026.jackcushman.org/materials/index.json` — `GET` returns a table of contents with one URL per matter file, such as `materials/README.md` and `materials/authority/bates-v-post-office-no-3.txt`.

If that works, use the remote index as a faux in-house data store. Fetch the index first, then fetch only the specific files the user's tool needs; don't load the whole matter into context unless the user explicitly asks. Build inside artifacts/canvas.

### Setting 3: neither local files nor CORS access

If you can't reach the local filesystem and can't fetch the remote index (e.g. a sandboxed artifact/canvas with no network), approximate local file access by having the user upload the matter:

- Build the artifact so it first prompts the user to upload `mini-matter.zip` (the bundle of this directory).
- Unzip it in the browser (e.g. with a small library like JSZip loaded from a CDN if the sandbox allows, or whatever the host environment supports) and hold the file contents within the artifact environment for further use.
- Then run the tool against that in-memory store, the same way you would against `files.js` in Setting 1.

This gives the user a one-time upload step in exchange for an otherwise self-contained tool.

## API access

A shared OpenRouter key for the class is available at:

> `https://lai2026.jackcushman.org/api/key` — `GET` returns `{"key": "sk-or-..."}` with permissive CORS.

This is available to support users whose project ideas require LLM calls within their software, for use if you are running in a context that does not offer a built-in inference endpoint. Build the software to use the key frugally — it is pooled across all participants for the duration of the workshop.

- Prefer cheap models for iteration (e.g. `openai/gpt-4o-mini`, `anthropic/claude-haiku-4-5`).
- Browser-direct calls are fine — OpenRouter supports CORS.
- Fetch the key from the URL above at runtime rather than hardcoding it in source. The key has a low spending limit and will be rotated after the class.

## Submitting work

Each team's worksheet contains an `{{UPLOAD_URL}}` of the form `https://lai2026.jackcushman.org/upload/<token>` — that's where their project files should land for the instructor to review.

If the user asks you to submit, or it's the end of class:

1. Help them produce a zip of the project (exclude `node_modules`, `.venv`, `__pycache__`, build outputs).
2. Either:
   - Open the upload URL and let them drag the zip onto it, or
   - `POST` the zip directly to the team's URL as `multipart/form-data` with field name `files`. Example: `curl -F 'files=@project.zip' https://lai2026.jackcushman.org/upload/<token>`.
3. Confirm the upload page shows ✓ for each file.

## Missing files

The matter is intentionally pared down. References to documents that are not present here (such as an exhibit mentioned in a witness statement or trial transcript but not included) are part of the fiction.

If the user's project would benefit from additional synthetic material that isn't on disk (internally referenced or not), offer to fabricate it in keeping with what's already here (consistent names, dates, voices, outcomes), and/or suggest modified goals to work with the existing data, and let the user decide.

## Planted issues

The matter contains a small number of intentional inconsistencies, contradictions, and discovery/citation errors, planted as discovery surface for the kinds of tools participants are likely to build: cite-checkers, contradiction detectors, privilege-log auditors, redaction-quality tools, and billing review. The specific list is held in instructor materials and is not enumerated here. If a tool finds something that looks like an error in the corpus, that is the point: the participant should treat it as a finding to investigate, not a bug to report.
