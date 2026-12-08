# Company Setup Guide

This workspace contains a complete multi-agent company structure: 51 department agents across 10 departments (plus 5 auxiliary RLM chunk-analysis specialists), department task boards, governance documents, and optional orchestration tooling.

## Prerequisites

- **Claude Code CLI** (`fcc` / `claude`) — install and authenticate. Verify: `claude --version` (requires ≥ 1.0.33).
- **Git** — for cloning and version control.

## Clone & Initialize

```bash
git clone <this-repo>
cd <repo-name>
```

## Verify Agents & Orchestration

- **Agents:** Run `/agents` in Claude Code to confirm all 51 department agents (`plan-`, `res-`, `eng-`, `design-`, `mkt-`, `orch-`, `rebel-`, `elite-`, `sec-`, `qa-`) and 5 auxiliary RLM agents (`rlm-`) load cleanly.
- **Team orchestration:** The 10 `` skills live directly in `.claude/skills/`. Confirm they appear via `/help`:
  - `orchestrating`, `team-management`, `task-system`, `messaging`, `agent-types`, `orchestration-patterns`, `spawn-backends`, `error-handling`, `rlm-pattern`, `jsonl-log-analyzer`
- **Agent Teams:** `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` is already set in `.claude/settings.json`.
- **Windows note:** `` runs in `in-process` mode on Windows terminals (tmux/iTerm2 split panes unsupported). `cas` is active via WSL (`wsl /home/hp/.local/bin/cas serve`).

## Optional: Install `cas` (MCP Server)

`cas` is installed in WSL at `/home/hp/.local/bin/cas` (no Windows binary exists). The project must be initialized before use.

### Prerequisites
- WSL with `cas` available at `/home/hp/.local/bin/cas`.

### Initialize in the project directory
```bash
wsl bash -c 'cd <repo-path> && /home/hp/.local/bin/cas init'
```
This creates `.cas/config.toml` (with `[sync] enabled = true`).

### `.mcp.json` registration
`.mcp.json` uses the WSL launcher:
```json
{
  "mcpServers": {
    "cas": {
      "command": "wsl",
      "args": ["/home/hp/.local/bin/cas", "serve"]
    }
  }
}
```

### WSL environment caveat
`cas` exists only in WSL. Bare `cas` commands will fail on Windows; invoke via `wsl /home/hp/.local/bin/cas ...`. Local overrides (e.g., the WSL path) belong in `.claude/settings.local.json`.

### Verify
```bash
wsl test -f <repo-path>/.cas/config.toml
wsl bash -c 'cd <repo-path> && timeout 5 /home/hp/.local/bin/cas serve'
```

## Governance

- `TASKS_MASTER.md` — company roadmap, milestones, blockers, department board links
- `ORG_CHART.md` — all 10 departments (51 core agents) + 5 auxiliary RLM specialists
- `CLAUDE.md` — operating constitution, 4-phase workflow, task management architecture
- `LOG.md` — session handoff log

## Department Task Boards

10 boards live in `tasks/`: planning.md, research.md, eng.md, design.md, mkt.md, orch.md, rebel.md, elite.md, sec.md, qa.md.

## Excluded from Git

`temp-agents/` and `temp-tools/` (scaffolding source material), `.env*`, OS cache files, and `.vscode/` are ignored via `.gitignore`.
