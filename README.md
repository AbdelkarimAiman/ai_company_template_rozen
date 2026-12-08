# RoZen AI Company Template

An autonomous, multi-agent software & research organization framework built for **Claude Code**. It structures **51 specialized AI agents** across **10 functional departments** (plus **5 auxiliary RLM chunk-analysis specialists** for large codebases/documents), governed by a central constitution (`CLAUDE.md`), persistent SQLite memory (`cas`), optional cross-model verification (`codex`), and swarm orchestration skills.

---

## Core Architecture

### 1. Governance & Tracking Layer
* **`CLAUDE.md`** — The organization's constitution: defines routing rules, delegation protocols, quality gates, and multi-agent operating standards.
* **`ORG_CHART.md`** — Full organizational hierarchy, reporting lines, and inter-department escalation paths.
* **`TASKS_MASTER.md`** — Company-wide master task registry, active epics, and milestone tracking.
* **`LOG.md`** — Chronological audit log of major architectural decisions, reviews, and deliverables.
* **`SETUP.md`** — Detailed environment configuration and MCP troubleshooting guide.
* **`tasks/*.md`** — 10 dedicated department Kanban boards for isolated task execution.

### 2. Organizational Structure (10 Departments · 51 Agents)

| Code | Department | Board | Agents | Focus Areas |
| :--- | :--- | :--- | :---: | :--- |
| **`orch`** | **Orchestration** | `tasks/orch.md` | 2 | Multi-agent coordination & workflow routing |
| **`plan`** | **Planning & Product** | `tasks/planning.md` | 4 | Product management, business analysis, Scrum & roadmaps |
| **`eng`** | **Engineering** | `tasks/eng.md` | 9 | Frontend, backend, full-stack, mobile, APIs, GraphQL, MCP & LLM systems |
| **`design`** | **Design & UX** | `tasks/design.md` | 4 | UI/UX design, design-to-code bridge, accessibility & usability testing |
| **`qa`** | **Quality Assurance** | `tasks/qa.md` | 3 | Test automation, performance engineering & QA sign-off |
| **`sec`** | **Security & Compliance** | `tasks/sec.md` | 5 | Penetration testing, security audits, AD review & compliance |
| **`elite`** | **Elite Platform & Ops** | `tasks/elite.md` | 6 | Cloud architecture, DevOps, AI engineering, codebase orchestration & incident response |
| **`rebel`** | **Rebel Red-Team Audit** | `tasks/rebel.md` | 6 | Adversarial code review, chaos engineering, root-cause & deep architecture audits |
| **`res`** | **Research & Analysis** | `tasks/research.md` | 7 | Market & competitive intelligence, academic/scientific literature & data analysis |
| **`mkt`** | **Marketing & Growth** | `tasks/mkt.md` | 5 | SEO, landing page copywriting, content strategy & growth loops |

### 3. Integrated Tools & Skills (`.mcp.json` & `.claude/`)
* **`cas` (Context & Agent System — 13 MCP Tools + 7 Project Skills):** Provides persistent local SQLite memory (`.cas/`), hybrid semantic search, task leases, and supervisor/worker checklists across sessions.
* **`codex` (optional external MCP):** Not configured in `.mcp.json` by default. If you have a local Codex MCP server, register it in your own `.mcp.json` for independent cross-model critique; otherwise agents fall back to built-in tools.
* **`claude-team-orchestration` (`*` — 10 Plugin Skills):** Supplies multi-agent swarm patterns, Recursive Language Model (RLM) chunking for large codebases/documents, and inter-agent messaging.

---

## Quick Start

### Prerequisites
* [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated.
* **Windows Users:** WSL2 (Ubuntu) with `cas` installed at `/home/<user>/.local/bin/cas` (update the username path in `.mcp.json` and `.claude/settings.json` if different).
* **Linux / macOS Users:** `cas` installed in your `$PATH`.

### Setup Steps

1. **Create a new repository from this template:**
   Click **Use this template** on GitHub to create a clean private workspace for your company or project, then clone it locally:
   ```bash
   git clone https://github.com/<your-username>/<your-company-repo>.git
   cd <your-company-repo>
   ```

2. **Initialize local persistent memory (`.cas/`):**
   - **Windows (PowerShell via WSL2):**
     ```powershell
     wsl /home/hp/.local/bin/cas init
     ```
   - **Linux / macOS:**
     ```bash
     cas init
     ```
   *(Note: `.cas/` is git-ignored by default so local memory databases never pollute your repository.)*

3. **Launch Claude Code & verify connections:**
   Start your session inside the repository root and verify that all MCP servers and skills are active:
   ```text
   /mcp
   /skills
   ```
   Confirm `cas` shows a green checkmark (✓). `codex` is optional and appears only if you configured it locally. All skills (`*` and `cas-*`) should be loaded.

---

## Repository Hygiene & Dual-Repo Workflow

- **Template vs. Workspace:** Keep this template repository strictly for structural improvements (agent prompts, `CLAUDE.md`, skills, and tooling). Execute real client or internal projects inside a separate repository created from this template.
- **Pulling Template Updates into an Active Workspace:**
  ```bash
  git remote add template https://github.com/AbdelkarimAiman/rozen.git
  git fetch template
  git merge template/master --allow-unrelated-histories
  ```
- **Backing Up Local Memory:** Periodically archive the local `.cas/` directory to external cloud storage (e.g., Google Drive) rather than committing binary SQLite files to Git.
