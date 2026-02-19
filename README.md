# Super Supervisor — Digital Twin Command Center

A live demo of a human-in-the-loop AI workforce management interface for healthcare revenue cycle operations.

**[Live Demo →](https://YOUR-USERNAME.github.io/super-supervisor/)**

---

## What It Is

A single human supervisor oversees a fleet of software agents that execute repetitive administrative tasks — updating patient demographics in EPIC, checking claim status at payor portals, verifying eligibility, checking prior authorizations. The **Digital Twin** engine autonomously manages the agents and only escalates to the human when genuinely human judgment is required.

```
Human Supervisor
      │
      ▼
Super Supervisor UI  ←─ alerts only for exceptions
      │
      ▼
Digital Twin Engine  ─── manages work, monitors health
      │
  ┌───┼───────────────┐
  ▼   ▼               ▼
EPIC  Aetna Portal   UHC Portal  ...
Bots  Bots           Bots
```

## Features

- **6 parallel agents** across EPIC EMR, Aetna, UHC, BCBS, and Eligibility Gateway
- **4 task types**: Update Demographics, Check Claim Status, Verify Eligibility, Check Prior Auth
- **4 intervention types** with working modals:
  - 🔐 **MFA** — 6-digit code entry with countdown timer
  - 🖼 **CAPTCHA** — image-grid challenge
  - 👤 **Human Review** — ambiguous patient match resolution
  - ⚠ **System Error** — retry or abandon decision
- **Real-time simulation** with 1×/2×/4× speed control
- **Pre-seeded failure cases** for every failure taxonomy entry
- **Summary reporting** — throughput, agent utilization, failure analysis by reason
- **JSON-driven** — all agents, tasks, and synthetic data defined in `data/`

## Project Structure

```
super-supervisor/
├── index.html                  # Single-page app (HTML/CSS/JS)
├── PRD.md                      # Full product requirements document
└── data/
    ├── agents.json             # Agent definitions & capabilities
    ├── tasks.json              # Task templates, queue, history
    └── synthetic-data.json     # Fake patients, claims, prior auths
```

## Running Locally

**Option A — open directly:**
```bash
open index.html   # macOS
xdg-open index.html  # Linux
```

**Option B — local server (ensures JSON fetch works):**
```bash
python3 -m http.server 8080
# → http://localhost:8080
```

## Deploying to GitHub Pages

1. Create a new repo on GitHub
2. Push this project:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Super Supervisor demo"
   git remote add origin https://github.com/YOUR-USERNAME/super-supervisor.git
   git push -u origin main
   ```
3. In your repo settings: **Pages → Source → GitHub Actions**
4. The workflow in `.github/workflows/pages.yml` deploys automatically on every push to `main`

Your app will be live at `https://YOUR-USERNAME.github.io/super-supervisor/`

## Architecture Notes

- **No backend, no build step** — pure HTML5/CSS/JS, runs entirely in the browser
- Simulation engine uses `setInterval` to drive task lifecycle (progress, interventions, completions)
- JSON data files are fetched at startup; app falls back to embedded constants if running from `file://`
- All synthetic data is fake — no real PHI

## PRD

See [`PRD.md`](PRD.md) for the full product requirements document covering agent catalog, task types, intervention handling, data model, and success metrics.

---

MIT License
