# Company Setup Guide

This workspace contains a complete multi-agent company structure: 51 agents across 10 departments, department task boards, governance documents, and optional orchestration tooling.

## Prerequisites

- **Claude Code CLI** (`fcc` / `claude`) — install and authenticate. Verify: `claude --version` (requires ≥ 1.0.33).
- **Git** — for cloning and version control.

## Clone & Initialize

```bash
git clone <this-repo>
cd <repo-name>
```

## Verify Agents & Orchestration

- **Agents:** Run `/agents` in Claude Code to confirm all 51 agents load under their department prefixes (`plan-`, `res-`, `eng-`, `design-`, `mkt-`, `orch-`, `rebel-`, `elite-`, `sec-`, `qa-`).
- **Team orchestration:** The `claude-team-orchestration` plugin lives in `.claude/plugins/`. Confirm the `swarm:` skills appear via `/help`:
  - `swarm:orchestrating`, `swarm:team-management`, `swarm:task-system`, `swarm:messaging`, `swarm:agent-types`, `swarm:orchestration-patterns`, `swarm:spawn-backends`, `swarm:error-handling`, `swarm:rlm-pattern`, `swarm:jsonl-log-analyzer`
- **Agent Teams:** `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` is already set in `.claude/settings.json`.

## Optional: Install `cas` (MCP Server)

`cas` is intentionally **not bundled** (no pre-built Windows binary exists). It is disabled in `.mcp.json` so Claude starts cleanly without MCP errors.

To enable it:

**macOS / Linux:**
```bash
# Option A: pre-built binary (v1.0)
curl -L https://github.com/codingagentsystem/cas/releases/download/v1.0/cas-x86_64-unknown-linux-gnu.tar.gz | tar xz -C ~/.local/bin
# (macOS: use cas-aarch64-apple-darwin.tar.gz)

# Option B: build from source
cargo install cas
```

**Windows:**
```bash
cargo install cas   # requires the Rust toolchain
```

Then re-enable in `.mcp.json`:
```json
{
  "mcpServers": {
    "cas": {
      "command": "cas",
      "args": ["serve"]
    }
  }
}
```

Verify with: `cas doctor`

## Governance

- `TASKS_MASTER.md` — company roadmap, milestones, blockers, department board links
- `ORG_CHART.md` — all 10 departments, 51 agent names
- `CLAUDE.md` — operating constitution, 4-phase workflow, task management architecture
- `LOG.md` — session handoff log

## Department Task Boards

10 boards live in `tasks/`: planning.md, research.md, eng.md, design.md, mkt.md, orch.md, rebel.md, elite.md, sec.md, qa.md.

## Excluded from Git

`temp-agents/` and `temp-tools/` (scaffolding source material), `.env*`, OS cache files, and `.vscode/` are ignored via `.gitignore`.
