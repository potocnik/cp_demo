# Presenter Notes — CoPilot Advanced Features

These notes are written to be used on the presenter's screen while the audience sees `docs/ai/cp_demo.md` on the projector.

## Setup (before start)

- Plug laptop into projector and set mirroring/extended display as preferred.
- Open the repository root in VS Code.
- Open `docs/ai/cp_demo.md` and `docs/ai/presenter.md` side-by-side (split editor) or on separate displays.
- Ensure Copilot extension(s) are installed and you are signed in (if available).
- If using MCP demos, have the MCP server running locally (optional). If not available, be ready to show the architecture and explain.

## Slide-by-slide cues and commands

- Slide: "How we'll run this session"
  - Say: "Hands-on, informal. I will ask you to pick an exercise at 0:20." Keep tone light.

- Slide: "Quick intro: MLMs and CoPilot"
  - Keep explanation short. Emphasize: models learn statistical patterns; Copilot provides an interface.

- Slide: "Why this matters"
  - Call out three audience buckets (technical, career, marketing/psych).

- Slide: "Outline & Time blocks"
  - Confirm they agree to pick an exercise and that timings are flexible.

- Slide: "Main exercise — 3 choices"
  - Read the 3 options and ask the group to pick. If split, choose the one that matches attendee interest.

- Exercise-specific slides:
  - Use inline Copilot generation live. Example: open a new file and type a prompt as a comment, then trigger Copilot suggestion.
  - Commands to open Copilot Chat (if installed): Command Palette > 'Copilot Chat: Open' (or click the Copilot icon).

- Slide: "Advanced features to demo"
  - Demo sequence:
    1. Show 'Commands (slash /)' — open the command palette and show Copilot or Chat commands.
    2. Show 'References (#)' — open a code file, comment with a #reference and ask Copilot to generate a function that uses that file. Highlight how context influences output.
    3. Show MCP server diagram — explain roles and answer architecture Qs.

- Slide: "MCP servers — architecture diagram"
  - Explain: editor -> MCP server -> model(s) -> plugins, emphasize audit and context enrichment.

- Slide: "Live demo checklist"
  - Follow the steps and run them slowly while narrating. If a network-dependent demo might fail, have a fallback (a prepared code snippet) and paste it.

- Slide: "Tips for showing slides one at a time"
  - If preview extension supports reveal.js or slide mode, use it; otherwise use folding and `---` to visually separate slides.

- Slide: "Resources and quick commands"
  - Show keyboard shortcuts (Ctrl+Shift+P, Ctrl+Shift+V). Use terminal (Ctrl+`) for quick shell commands.

- Slide: "Summary" / "Q&A"
  - Provide next steps: try Copilot on small projects, experiment with MCP patterns, and consider safety/audit requirements.

## Example live commands and snippets (copy-paste in demo)

- Generate a 6-chapter outline (in a markdown file):
  - Type as a comment or prompt: `Generate a 6-chapter outline for a 30k-word book called "<TITLE>" aimed at <AUDIENCE>.`

- Scaffold a React component quickly:
  - Create a file `src/components/LeadForm.jsx` and add a comment: `// Generate accessible lead form component that posts to /api/leads` then trigger Copilot.

- Quick server scaffolding (Node/Express) hint:
  - Create `server/index.js` and add a comment: `// Small Express server with /api/leads endpoint that writes to leads.json` and use Copilot to generate.

## Safety and live-demo fallbacks

- If Copilot doesn't generate what you expect, try:
  - Rephrasing prompt with more context (open files included in the workspace help a lot).
  - Copying expected code from prepared snippets below.

Prepared snippet (backup):

```js
// server/index.js (fallback)
const express = require('express');
const fs = require('fs');
const app = express();
app.use(express.json());
app.post('/api/leads', (req, res) => {
  const leads = JSON.parse(fs.readFileSync('leads.json', 'utf8') || '[]');
  leads.push({time: Date.now(), ...req.body});
  fs.writeFileSync('leads.json', JSON.stringify(leads, null, 2));
  res.json({ok:true});
});
app.listen(3000, ()=> console.log('listening 3000'));
```

## Closing notes for presenter

- Encourage attendees to try Copilot themselves after the session.
- Offer to share the slides and any generated artifacts (zip or GitHub link).
- Suggest follow-ups: 1) deeper MCP demo with a running server, 2) GitHub Actions + deploy pipeline, 3) a workshop on evaluation & safety for LLMs.

---

If you want, I can also generate a small sample project scaffold (React + Express) in this repo to use during the demo — say the word and I will add it along with quick run instructions.
