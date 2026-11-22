# Learning Goal 3

**Title:**
Build a Terminal-Based Agentic LLM Harness with a Dynamic Tool System in Node.js

---

## 1. What will you achieve?

I will design and build a working, interactive command-line agentic harness for Large Language Models using Node.js and TypeScript, without relying on high-level agent frameworks (such as LangChain or AutoGen). The harness will communicate with any OpenAI-compatible Chat Completions endpoint, manage multi-turn reasoning and parallel tool execution in a loop, and expose a rich terminal interface built with Ink (React for CLI).

Concretely, the finished harness will include:
1. **A multi-turn agent reasoning loop** supporting OpenAI-format function calling, parallel tool execution (`Promise.all`), conversation history management, and automatic HTTP 429 rate-limit handling using `Retry-After` headers and exponential backoff.
2. **A dynamic plugin-style tool loader (`toolManager`)** that automatically discovers and loads TypeScript tool modules from `tools/default/` and `tools/user/` at startup and validates their function schemas.
3. **An interactive terminal UI built with Ink** featuring static scrollback history, a custom Markdown-to-terminal renderer (headings, lists, tables, code blocks, blockquotes, links), a live thinking spinner, and per-call execution status indicators.
4. **A 12-tool default capability suite** covering:
   - **Filesystem & shell:** listing directories, reading files, writing files (with type-safety fallback for malformed LLM arguments), deleting files, creating directories, multi-edit string replacement with colored unified terminal diffs and UTF-16LE/UTF-8 encoding detection, and executing shell commands with live stdout/stderr streaming.
   - **Web, documents & external services:** web search via the Brave Search API, local and remote PDF text extraction, OAuth2-authenticated Reddit reading with recursive JSON payload simplification to conserve context tokens, and two Dutch e-commerce/marketplace search tools (Marktplaats JSON API with price/sort filtering and Megekko HTML scraping with Cheerio).

**I will be finished when:**
I have a documented TypeScript Node.js repository that starts up in the terminal via Ink, dynamically loads all 12 default tools plus custom user tools, and successfully completes multi-step real-world tasks (such as researching products across web/Reddit/Dutch shops, reading PDFs, and editing local code files with diff previews) against an OpenAI-compatible LLM.

---

## 2. Why do you want to achieve it?

During the minor we explore how to apply AI models, but off-the-shelf chat interfaces and heavy frameworks hide the mechanics of how an LLM actually becomes an "agent." Building the entire execution loop, tool-dispatch layer, context-budget protections, and terminal UX myself will teach me what breaks in practice when models interact with real environments—such as malformed tool arguments, oversized API payloads blowing up context windows, rate limits, and brittle file edits.

This skill directly supports my Term 2 Big Project direction by giving me a lightweight, model-agnostic agentic foundation that I can extend with domain-specific tools simply by dropping new `.ts` files into a folder. Beyond the minor, understanding low-level tool orchestration and human-in-the-loop CLI design is directly relevant to building reliable developer tools and AI-assisted workflows.

---

## 3. How will you achieve it?

1. **Set up the project foundation and configuration layer:** Initialize a TypeScript Node.js project with strict typing (`types.ts`), an externalized `config.json` loader (`config.ts`) for model endpoints and API keys (OpenAI-compatible API, Brave Search, Reddit OAuth), and the `openai` and `ink` dependencies.
2. **Implement the dynamic tool manager and core agent loop:** Build `toolManager.ts` to scan `tools/default` and `tools/user` dynamically via file URLs, register valid function-calling tools, and wire them into the `while (true)` chat-completion loop in `App.tsx` with parallel tool execution and exponential-backoff retry logic for 429 responses.
3. **Build the Ink terminal interface:** Create `main.tsx` and modular components (`App.tsx`, `ChatMessage.tsx`, `MarkdownRenderer.tsx`, `ThinkingIndicator.tsx`, `ToolCallDisplay.tsx`) using `marked` to tokenize and render LLM Markdown cleanly in the terminal alongside non-blocking raw keyboard input.
4. **Develop and harden the 12 default tools:**
   - Implement filesystem and shell tools (`list_files`, `read_file`, `write_file`, `delete_file`, `make_directory`, `run_command`) and build `edit_file` using the `diff` library for sequential multi-edits, collision detection, and ANSI-colored line diffs.
   - Implement external retrieval tools (`search_web` with rate-limit pacing, `read_pdf` via `pdf-parse`, `read_reddit` with cached OAuth2 `client_credentials` tokens and payload pruning, `search_marktplaats`, and `search_megekko` via `cheerio`).
5. **Verify through end-to-end tasks:** Test the harness on multi-step prompts (e.g., querying hardware prices across Marktplaats and Megekko, summarizing a PDF specification, and editing a TypeScript file in the workspace) and document architecture choices and failure modes encountered.

---

## 4. Who or what do you need?

**People:**
- **Minor instructors:** Periodic architecture and code-design feedback during check-ins, especially around safe shell execution, error handling, and scope control.
- **Fellow minor students:** Two peers to test the CLI on fresh tasks in Week 9/10 and report usability issues in the terminal UI or unclear tool outputs.

**Tools & software:**
- Node.js (with native TypeScript execution / ESM support) and npm.
- Core packages: `openai`, `ink`, `react`, `marked`, `diff`, `cheerio`, and `pdf-parse`.
- Git and a terminal emulator with full TTY raw-mode and ANSI color support.

**Data & resources:**
- API access and keys for an OpenAI-compatible LLM endpoint, Brave Search API, and Reddit OAuth application credentials (`client_id` and `client_secret`).
- OpenAI Function Calling / Chat Completions API documentation, Ink component documentation, and public endpoint structures for Marktplaats and Megekko.

**Possible obstacles, and what I will do about them:**
- **LLMs returning invalid argument types or failing exact string matches when editing files:** Add defensive argument coercion in `write_file` (e.g., JSON-stringifying accidental objects) and strict pre-checks with clear error messages in `edit_file` (collision detection, multiple-occurrence checks) so the model can self-correct on the next loop iteration.
- **Context window overflow from large API responses (e.g., Reddit comment trees):** Write a recursive payload-simplification function in `read_reddit` to strip metadata bloat and keep only IDs, authors, scores, titles, text, permalinks, and nested replies.
- **API rate limits and external site changes:** Implement `Retry-After` / exponential backoff in the main completion loop, request pacing in `search_web`, and isolated try/catch error strings per tool so a single failed web fetch never crashes the agent session.

---

## 5. Timeline

**Start date:** 2026-11-29

**Target completion date:** 2027-02-02

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1. Core loop & plugin loader | TypeScript project configured; `toolManager` loads `.ts` tools dynamically and `App` completes multi-turn OpenAI tool-call loops with 429 retries. | 2026-12-16 |
| 2. Interactive Ink CLI | Full terminal UI (`ChatMessage`, `MarkdownRenderer`, `ThinkingIndicator`, `ToolCallDisplay`) renders Markdown, spinners, and live tool status. | 2026-12-30 |
| 3. Local & external tool suite | All 7 local filesystem/shell tools (including ANSI-diff `edit_file`) and all 5 web/PDF/Reddit/shopping tools implemented and individually verified. | 2027-01-26 |
| 4. End-to-end validation | Multi-step agent tasks tested end-to-end with peer feedback incorporated and final write-up completed. | 2027-02-02 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 3 - Node.js Agentic LLM Harness
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Core Architecture
    Project setup and OpenAI config      :a1, 2026-11-29, 7d
    Agent loop and dynamic toolManager   :a2, after a1, 10d
    Core loop ready                      :milestone, m1, 2026-12-16, 0d

    section Terminal UI
    Ink layout, Markdown and indicators  :b1, after a2, 14d
    Interactive CLI ready                :milestone, m2, 2026-12-30, 0d

    section Tool Suite
    Filesystem, diff edit and shell tools:b2, after b1, 14d
    Web, PDF, Reddit and shop tools      :c1, after b2, 13d
    All 12 tools integrated              :milestone, m3, 2027-01-26, 0d

    section Finish
    End-to-end testing and write-up      :c2, after c1, 7d
    Final harness delivered              :milestone, m4, 2027-02-02, 0d
```

---

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 2026-11-22 | Finalized architecture scope, tool list, and milestone timeline for the Node.js agentic harness. | Starting project setup and OpenAI SDK configuration. |