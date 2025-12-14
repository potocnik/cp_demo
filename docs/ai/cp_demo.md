# CoPilot Advanced Features — Live Demo

> Length: 2 hours total (1h30 talk/demo + 30m Q&A)

---

<!-- slide -->

## How we'll run this session

- Very informal, hands-on, laptop + projector
- Use Visual Studio Code (tips in presenter notes)
- Demonstrations driven by a small local project diqrectory
- I will show advanced Copilot features in action: Commands (/), References (#), and MCP servers

---

<!-- slide -->

## Quick intro: MLMs and CoPilot (5 minutes)

- MLM = masked / mixture / modern large language models — in practice: transformer-based models trained on large corpora to predict text.
- What Copilot is (brief): a set of developer tools and extensions (in VS Code) that use LLMs to provide inline suggestions, chat, code generation, and context-aware actions.
- Key idea: LLMs produce text conditioned on context; Copilot integrates that into your editor and workflows.

---

<!-- slide -->

## Why this matters for you

- For technical attendees: speed up development, scaffolding, refactors, and idea iteration.
- For career-changers: rapid prototyping to explore product ideas and build portfolios.
- For psychology / marketing: use LLMs to generate personas, messaging, A/B copy, and to prototype experiments.

---

<!-- slide -->

## Outline & Time blocks

- 0:00–0:10 — Intro & tools setup (10m)
- 0:10–0:20 — Short LLM primer + Copilot quick demo (10m)
- 0:20–1:20 — Main exercise (60m)
    - 0:20–0:25 — Choose exercise & sketch MVP (5m)
    - 0:25–0:40 — Implementation: scaffolding + Copilot commands (15m)
    - 0:40–0:55 — Iterate: add features, tests, docs (15m)
    - 0:55–1:20 — Deploy/packaging demo or architecture deep-dive (25m)
- 1:20–2:00 — Q&A (40m; flexible for deeper dives)

Note: timings are flexible; the group chooses an exercise at 0:20.

---

<!-- slide -->

## Main exercise — 3 choices (pick one)

1) Book-as-product: iterate a short book idea from concept -> chapter outline -> sample chapter -> marketing blurb. (Great for creative + psychology uses.)

2) eMarketing website + backend: scaffold a static marketing site (React or simple HTML) plus a small server to collect leads, add a deploy step to AWS (S3 + CloudFront or simple Elastic Beanstalk). (Great for web/dev + product demos.)

3) Compliance assistant: a small CLI/web tool that ingests policy doc and answers compliance questions (show architecture that would appeal to corporate clients). (Great for contractor/enterprise demos.)

We'll sketch MVPs for each and — if time — implement core bits for the chosen one.

---

<!-- slide -->

## Exercise 1: Book development (breakdown)

- 0:25–0:30 — Choose genre + target audience (5m)
- 0:30–0:35 — Generate a working title + 6-chapter outline (5m)
- 0:35–0:45 — Expand chapter 2 into a 700–1000 word sample and produce a short marketing blurb (10m)
- 0:45–0:55 — Iterate tone & perform a quick A/B for two back-cover copies; pick best (10m)

Tools: Copilot inline suggestions, Chat (if available), document templates, VS Code file references for re-use.

---

<!-- slide -->

## Exercise 2: eMarketing site + backend (breakdown)

- 0:25–0:30 — Choose stack: (Vanilla HTML/CSS + server) or (React + Node/Express) (5m)
- 0:30–0:40 — Scaffold pages + lead form; Copilot commands to generate components (10m)
- 0:40–0:50 — Implement server endpoint to capture leads and write to a simple file/DB (10m)
- 0:50–1:05 — Add CI or simple deploy to AWS S3/CloudFront OR show a dockerized deployment (15m)

Tips: Use Copilot commands to scaffold routes, tests, and Dockerfile quickly; show references to existing code in workspace to influence suggestions.

---

<!-- slide -->

## Exercise 3: Compliance assistant (breakdown)

- 0:25–0:30 — Define data input (PDF / text) and queries (5m)
- 0:30–0:45 — Build an ingestion script and a small query API (15m)
- 0:45–1:00 — Wire a simple UI that forwards queries to the API; demo question answering (15m)
- 1:00–1:20 — Discuss enterprise requirements: auditing, human-in-loop, rate-limiting, legal controls (20m)

Merits: Shows how LLMs help extract and answer policy questions fast; highlights necessary guardrails for production.

---

<!-- slide -->

## Advanced features to demo (live)

- Commands (slash /): show the Copilot command menu (or Command Palette) to run generation actions and apply them inline.
- References (#): show how Copilot uses open files and workspace context — add a reference link to a function or comment and regenerate code.
- MCP servers: show diagram and explain how a local MCP server can be used to host model-based services and integrate with Copilot workflows.

---

<!-- slide -->

## MCP servers — architecture diagram

```mermaid
flowchart LR
  subgraph Local Dev
    VSCode["VS Code + Copilot"]
    DevRepo["Project files / workspace"]
  end

  subgraph MCP
    MCPServer["MCP server (adapter/service)"]
    Models[("LLM / Model Provider")]
    Plugins["Extensions / Actions / Tools"]
  end

  VSCode -->|Requests| MCPServer
  MCPServer -->|Calls| Models
  MCPServer -->|Invokes| Plugins
  Models -->|Responses| MCPServer -->|Results| VSCode
  DevRepo -->|Context| MCPServer
```

Notes: MCP stands for Model Context Protocol — the idea is a small server that mediates between the editor and model(s), providing contextual signals (open files, references, user preferences), caching, plugin execution, and access control.

---

<!-- slide -->

## MCP server use cases

- Centralized access to private models (on-prem / enterprise)
- Audit logging of model calls for compliance
- Context enrichment: index repo + provide semantic search to the model
- Orchestration: chain-of-thought, tool use (code execution, DB queries)

---

<!-- slide -->

## Live demo checklist (short)

1. Open the project folder in VS Code
2. Open `docs/ai/cp_demo.md` in editor
3. Split editor: preview on right (View: Open Preview to the Side)
4. Open `docs/ai/presenter.md` in a second window (or separate monitor) for speaker notes
5. Show inline Copilot suggestions, and open Copilot Chat / Command Palette as needed

---

<!-- slide -->

## Tips for showing slides one at a time in VS Code

- Use heading levels and horizontal rules or `---` as separators.
- In many Markdown preview extensions, triple-hyphen lines are treated as slide breaks.
- You can also collapse sections and use the folding controls to focus on one section at a time.

---

<!-- slide -->

## Resources and quick commands (for presenter)

- Open Command Palette: Ctrl+Shift+P
- Markdown preview: Ctrl+Shift+V (or View > Open Preview)
- Split editor: Ctrl+\
- Toggle terminal: Ctrl+`

---

<!-- slide -->

## Summary (5 minutes)

- Copilot + VS Code can dramatically speed ideation, scaffolding, and iteration.
- Use Commands (/), References (#) and an MCP server to gain control, context and auditability.
- Focus on building an MVP, iterate live, then add safety/ops requirements.

---

<!-- slide -->

## Q&A (remaining time)

- Invite questions or propose deeper dives (architecture, ethics, technical demos, or hands-on pairing).

---

<!-- slide -->

## Appendix: Example prompts & anchors

- "Generate a 6-chapter outline for a 30k-word book about X aimed at Y audience."
- "Create a React component for a lead form that posts to /api/leads. Include validation and accessibility attributes."
- "Given this policy text (open file), summarize clauses relevant to data sharing in 5 bullets." 

---

<!-- slide -->

## End

Thank you — presenter notes are in `docs/ai/presenter.md`.
