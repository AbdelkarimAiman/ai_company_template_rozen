# Multi-Agent Company Template — Technical Audit & Issue Specification

- **Repository:** `rozen_ai_company_template`
- **Audit Date:** 2026-12-07
- **Audit Mode:** Static, read-only inspection (no existing template files modified)
- **Coverage:** Core governance docs (`CLAUDE.md`, `ORG_CHART.md`, `TASKS_MASTER.md`, `AGENTS.md`, `SETUP.md`, `LOG.md`), all 10 `tasks/*.md` boards, all 51 `.claude/agents/*.md` definitions (deep reads + programmatic audit), `.claude/settings.json`, `.claude/settings.local.json`, `.mcp.json`, `.gitignore`, and `.claude/plugins/claude-team-orchestration/`.

---

## Executive Summary of Findings

| Severity | Count | Issue IDs |
|---|---:|---|
| **Critical** | 4 | `ISSUE-001`, `ISSUE-002`, `ISSUE-003`, `ISSUE-004` |
| **High** | 4 | `ISSUE-005`, `ISSUE-006`, `ISSUE-007`, `ISSUE-008` |
| **Medium** | 4 | `ISSUE-009`, `ISSUE-010`, `ISSUE-011`, `ISSUE-012` |
| **Low** | 2 | `ISSUE-013`, `ISSUE-014` |
| **Total** | **14** | |

---

## Critical Issues (Workflow-Breaking)

### ISSUE-001: Non-Existent Reviewer Agent Referenced in Gate 3 (`eng-qa-reviewer`)
- **Severity:** Critical
- **Category:** Governance / Workflow Integrity
- **Affected Files:** `CLAUDE.md` (line 26)
- **Observed Problem:**
  `CLAUDE.md` Phase 3 ("Department Lead Review (Quality Gate)") states:
  > *"Send the Staff agent's output back to their **Department Lead** (and `eng-qa-reviewer` for code tasks)."*
  However, `.claude/agents/eng-qa-reviewer.md` does not exist, and `eng-qa-reviewer` is not listed anywhere in `ORG_CHART.md`.
- **Impact:** Literal execution of Gate 3 fails or stalls when attempting to invoke `eng-qa-reviewer` for code tasks.
- **Acceptance Criteria:**
  - Replace `eng-qa-reviewer` in `CLAUDE.md` with existing, valid agents from `ORG_CHART.md` (e.g., `qa-lead-qa-expert` for verification and `rebel-surgeon-reviewer` / `rebel-code-reviewer` / `rebel-lead-ponder-auditor` for adversarial code review).

### ISSUE-002: 47 of 51 Agents Mandated to Query Non-Existent `context-manager`
- **Severity:** Critical
- **Category:** Agent Runtime Contract / Prompt Defects
- **Affected Files:** 47 of 51 files in `.claude/agents/` (every agent **except** `mkt-growth-loops.md`, `rebel-lead-ponder-auditor.md`, `rebel-surgeon-reviewer.md`, `sec-ad-security-reviewer.md`)
- **Observed Problem:**
  47 agent definitions instruct the agent upon invocation to execute a mandatory initial query against a `context-manager` agent or tool (including structured JSON blocks like `"requesting_agent": "...", "request_type": "get_project_context"`). Neither a `context-manager` agent in `.claude/agents/` nor a `context-manager` MCP server in `.mcp.json` exists in this repository.
- **Impact:** Agents either halt asking for a missing dependency, waste turns searching for `context-manager`, or hallucinate context responses.
- **Acceptance Criteria:**
  - Remove all `context-manager` references and JSON query templates from all 47 agent files.
  - Replace with concrete company context discovery instructions (reading `TASKS_MASTER.md`, the agent's own `tasks/<department>.md`, and relevant repo files).

### ISSUE-003: Architectural Split-Brain Between `CLAUDE.md` Kanban and `claude-team-orchestration` (`swarm:`)
- **Severity:** Critical
- **Category:** Orchestration Architecture / Conflicting Rules
- **Affected Files:**
  - `CLAUDE.md`
  - `.claude/agents/orch-multi-agent-coordinator.md` (lines 12–13, 58)
  - `.claude/plugins/claude-team-orchestration/README.md` (lines 162–171)
  - `.claude/plugins/claude-team-orchestration/docs/getting-started.md` (lines 70–85)
- **Observed Problem:**
  The repository bundles two disconnected coordination paradigms with no bridge between them:
  1. `CLAUDE.md` enforces static Markdown Kanban boards (`tasks/*.md`, `TASKS_MASTER.md`, `LOG.md`) and sequential `meetings/YYYY-MM-DD-topic.md` files, and never mentions `swarm:` (`TeamCreate`, `TaskCreate`, `SendMessage`, `isolation: "worktree"`).
  2. `claude-team-orchestration` (`swarm` v1.4.0) explicitly warns in its `README.md` and `getting-started.md` that Claude will default to sequential execution unless `CLAUDE.md` contains an explicit directive to use `swarm:` orchestration patterns.
  3. `orch-multi-agent-coordinator.md` explicitly states: *"There is no runtime message bus in this repo"*, directly contradicting the `swarm:` plugin's `SendMessage` inbox system (`~/.claude/teams/{name}/inboxes/`).
- **Impact:** The CEO session under-utilizes parallel teams, or mixes `~/.claude/tasks/{team}/` state with `tasks/*.md` state without synchronization, causing state drift.
- **Acceptance Criteria:**
  - Define an explicit integration rule in `CLAUDE.md` specifying when to spawn `swarm:` teams vs. single subagents, and how runtime `TaskCreate`/`SendMessage` state maps back to durable `tasks/<department>.md` and `LOG.md` gates.
  - Reconcile `orch-multi-agent-coordinator.md` and `orch-workflow-orchestrator.md` with the available `swarm:` primitives.

### ISSUE-004: Zero Agents Know the Company Constitution or Gate Contract (`0 / 51`)
- **Severity:** Critical
- **Category:** Governance Alignment
- **Affected Files:** All 51 files in `.claude/agents/*.md`
- **Observed Problem:**
  A programmatic scan of all 51 agent files shows **0** actual references to `tasks/<department>.md`, `TASKS_MASTER.md`, `LOG.md`, `NEEDS REVIEW`, `APPROVED`, or `REJECTED` verdicts. (Only 4 incidental string matches appeared for the word `approved` in generic contexts inside `elite-codebase-orchestrator.md` and `plan-business-analyst.md`.)
- **Impact:** Subagents operate as generic standalone personas unaware of the company's 4-phase workflow, single-board isolation rule, or required Gate 2 / Gate 3 deliverables.
- **Acceptance Criteria:**
  - Add a standardized, concise **Company Protocol** block to all 51 agents specifying:
    - Staff: read assigned task in `tasks/<department>.md`, report all created/modified files, move task to `NEEDS REVIEW`.
    - Leads: decompose tasks with acceptance criteria (Phase 1) and emit explicit `APPROVED` or `REJECTED (with specific fixes)` verdicts (Phase 3).

---

## High Issues (Reliability, Security & Token Cost)

### ISSUE-005: Unconfigured / Non-Existent Tools and MCP Servers Declared in Agent Frontmatter
- **Severity:** High
- **Category:** Tooling & Runtime Compatibility
- **Affected Files:**
  - `.claude/agents/elite-codebase-orchestrator.md` (line 4): `airis-mcp-gateway, context-manager, error-coordinator, pied-piper, subagent-catalog:search, subagent-catalog:fetch`
  - `.claude/agents/design-ui-ux-tester.md` (line 4): `chrome-mcp, computer-use`
  - `.claude/agents/res-scientific-literature.md` (line 4): `mcp__bgpt__search_papers`
- **Observed Problem:**
  These 3 agents declare MCP/external tools in their YAML `tools:` list that are not configured in `.mcp.json` or `.claude/settings.json`.
- **Impact:** Invoking these agents can trigger missing-tool failures or force the agent into degraded fallback loops (`elite-codebase-orchestrator` explicitly enters `HALT STATE` on missing tools/boundaries).
- **Acceptance Criteria:**
  - Either configure/document the required MCP servers optionally in `.mcp.json` / `SETUP.md` (e.g., `bgpt`, browser MCP) or strip unconfigured ghost tools (`airis-mcp-gateway`, `context-manager`, `error-coordinator`, `pied-piper`, `subagent-catalog:*`, `computer-use`) from frontmatter.

### ISSUE-006: 45 of 51 Agents Reference Non-Existent or Unprefixed Collaborator Agents
- **Severity:** High
- **Category:** Agent Roster Consistency
- **Affected Files:** 45 of 51 `.claude/agents/*.md` files (all except `mkt-growth-loops.md`, `orch-multi-agent-coordinator.md`, `orch-workflow-orchestrator.md`, `rebel-lead-ponder-auditor.md`, `rebel-surgeon-reviewer.md`, `sec-ad-security-reviewer.md`)
- **Observed Problem:**
  45 agents include an `"Integration with other agents:"` section naming roles that do not exist in `ORG_CHART.md` (e.g., `sre-engineer`, `kubernetes-specialist`, `terraform-engineer`, `network-engineer`, `database-administrator`, `agent-organizer`, `task-distributor`, `knowledge-synthesizer`, `performance-monitor`, `error-coordinator`, `pied-piper`, `readme-generator`, `ux-researcher`, `brand-manager`, `pr-manager`, `data-analyst`), or using unprefixed names (e.g., `backend-developer` instead of `eng-backend-developer`).
- **Impact:** Leads and coordinators can attempt to delegate to nonexistent agent names, causing `Agent type not found` errors.
- **Acceptance Criteria:**
  - Remove or rewrite `"Integration with other agents:"` sections so every referenced agent uses its exact `ORG_CHART.md` prefixed identifier (e.g., `eng-backend-developer`, `qa-lead-qa-expert`).

### ISSUE-007: Excessive Prompt Bloat (`12,189` Lines) & Fabricated Telemetry / Delivery Claims
- **Severity:** High
- **Category:** Token Efficiency & Anti-Hallucination
- **Affected Files:**
  - 44 of 51 agents contain hardcoded dummy JSON status/query blocks (all except `design-design-bridge.md`, `mkt-growth-loops.md`, `orch-multi-agent-coordinator.md`, `orch-workflow-orchestrator.md`, `rebel-lead-ponder-auditor.md`, `rebel-surgeon-reviewer.md`, `sec-ad-security-reviewer.md`).
  - 36 of 51 agents contain fabricated `"Delivery notification:"` templates citing fake metrics (e.g., `"99.95% availability"`, `"Delivered 73% ahead of original timeline"`, `"1,847 test cases"`, `"892 qualified leads"`).
  - Total line count across all 51 agents is **12,189 lines** (~222–287 lines per legacy agent vs. 51–86 lines for modern agents).
- **Impact:**
  1. Massive system-prompt token waste on every agent spawn.
  2. In-prompt fake metrics prime LLMs to fabricate test counts, coverage percentages, and runtime stats rather than reporting verified observations.
- **Acceptance Criteria:**
  - Refactor bloated ~280-line legacy agent specs down to ~60–90 high-signal lines modeled on `rebel-lead-ponder-auditor.md`, `rebel-surgeon-reviewer.md`, `orch-workflow-orchestrator.md`, and `orch-multi-agent-coordinator.md`.
  - Delete all dummy progress JSON payloads and fabricated `"Delivery notification:"` examples; add an explicit grounding rule forbidding unreported metrics.

### ISSUE-008: Over-Privileged Write/Edit Tools on Phase 3 Review & Audit Agents
- **Severity:** High
- **Category:** Security / Separation of Duties
- **Affected Files:**
  - `.claude/agents/rebel-architect-reviewer.md` (`Read, Write, Edit, Bash, Glob, Grep`)
  - `.claude/agents/rebel-chaos-engineer.md` (`Read, Write, Edit, Bash, Glob, Grep`)
  - `.claude/agents/rebel-code-reviewer.md` (`Read, Write, Edit, Bash, Glob, Grep`)
  - `.claude/agents/rebel-error-detective.md` (`Read, Write, Edit, Bash, Glob, Grep`)
  - `.claude/agents/sec-ad-security-reviewer.md` (`Read, Write, Edit, Bash, Glob, Grep`)
  - `.claude/agents/sec-lead-security-engineer.md` (`Read, Write, Edit, Bash, Glob, Grep`)
- **Observed Problem:**
  Reviewers and challengers in `rebel-` and `sec-` have `Write` and `Edit` permissions, whereas peer reviewers (`rebel-lead-ponder-auditor.md`, `rebel-surgeon-reviewer.md`, `sec-compliance-auditor.md`, `sec-security-auditor.md`, `qa-lead-qa-expert.md`) properly omit `Write` and `Edit`.
- **Impact:** A Phase 3 reviewer can silently mutate source files instead of returning a `REJECTED` verdict to Phase 2 Staff, bypassing Gate 2/Gate 3 auditability and risking concurrent file-write conflicts during parallel reviews.
- **Acceptance Criteria:**
  - Restrict pure review/audit agents (`rebel-code-reviewer`, `rebel-architect-reviewer`, `rebel-error-detective`, `sec-ad-security-reviewer`) to read-only tools (`Read, Grep, Glob` and optionally `Bash` where test/command verification is required), or explicitly scope `Write` solely to report/task artifacts.

---

## Medium Issues (Configuration, Model Routing & Task Structure)

### ISSUE-009: Missing & Misaligned `model:` Assignments Across Roles
- **Severity:** Medium
- **Category:** Model Routing / Quality Risk
- **Affected Files:**
  - `.claude/agents/mkt-growth-loops.md` — **missing** `model:` field entirely.
  - `.claude/agents/plan-lead-project-manager.md` (`model: haiku`) — Department Lead.
  - `.claude/agents/mkt-lead-content-marketer.md` (`model: haiku`) — Department Lead.
  - Staff agents on `haiku`: `design-accessibility-tester.md`, `mkt-seo-specialist.md`, `plan-product-manager.md`, `plan-scrum-master.md`, `res-academic-writer.md`.
- **Observed Problem:**
  Current distribution across 51 agents: `sonnet`: 24, `inherit`: 19, `haiku`: 7, `MISSING`: 1. Two **Department Leads** (`plan-lead-project-manager` and `mkt-lead-content-marketer`) responsible for Phase 1 decomposition and Phase 3 quality gates are pinned to `haiku`, while subordinate staff (`plan-business-analyst`, `mkt-market-researcher`, `mkt-landing-page-copywriter`) use `sonnet`.
- **Impact:** Weak strategic planning and shallow Phase 3 reviews from Haiku-pinned Department Leads; undefined model inheritance behavior for `mkt-growth-loops.md`.
- **Acceptance Criteria:**
  - Add `model: sonnet` to `mkt-growth-loops.md`.
  - Upgrade all Department Leads (`plan-lead-project-manager`, `mkt-lead-content-marketer`, and strategic planning roles like `plan-product-manager`) to `sonnet` or `inherit`. Reserve `haiku` strictly for bounded, high-volume/low-ambiguity tasks.

### ISSUE-010: `SETUP.md` vs. `.mcp.json` Contradiction & Non-Portable Hardcoded WSL Path
- **Severity:** Medium
- **Category:** Environment Portability & Documentation Drift
- **Affected Files:**
  - `SETUP.md` (lines 24–57)
  - `.mcp.json` (lines 1–11)
  - `LOG.md` (Session 6 vs. Session 7)
- **Observed Problem:**
  `SETUP.md` explicitly states that `cas` is disabled in `.mcp.json` (`mcpServers: {}`) so Claude starts cleanly without MCP errors. In reality, `.mcp.json` currently enables `cas` using a machine- and user-specific Windows/WSL command:
  `"command": "wsl", "args": ["/home/hp/.local/bin/cas", "serve"]`.
- **Impact:** Anyone cloning this template on macOS, Linux, or another Windows machine (without user `hp` and WSL2 `cas` installed at `/home/hp/.local/bin/cas`) will experience MCP server startup failures.
- **Acceptance Criteria:**
  - Restore template `.mcp.json` to a clean, portable default (e.g., `{"mcpServers": {}}` or document `cas` setup cleanly) and keep personal WSL overrides in a gitignored local config or documented setup step.
  - Update `SETUP.md` and `LOG.md` to stay consistent.

### ISSUE-011: Stale `tasks/eng.md` Title & Missing Task Card Schema Across All 10 Boards
- **Severity:** Medium
- **Category:** Task Management Structure
- **Affected Files:** All 10 files in `tasks/*.md` (specifically `tasks/eng.md` line 1)
- **Observed Problem:**
  1. `tasks/eng.md` line 1 is titled `# Engineering & QA Task Board` even though QA was separated into `tasks/qa.md` (Department 10) in Session 4.
  2. All 10 boards contain only 4 bare headers (`## IN PROGRESS`, `## TODO`, `## NEEDS REVIEW`, `## DONE`) with no standardized task card format.
- **Impact:** Inconsistent task formatting across agents; missing fields for Task ID, owner, acceptance criteria, dependencies, modified file paths, and Lead/Rebel review verdicts.
- **Acceptance Criteria:**
  - Rename `tasks/eng.md` heading to `# Engineering & Programming Task Board`.
  - Add a standardized Markdown task-card template (comment or header block) to all 10 boards: ID, Title, Owner, Dependencies, Acceptance Criteria, Modified Files, and Review Verdict (`APPROVED` / `REJECTED`).

### ISSUE-012: Unmatched `cas` CLI Permissions & Missing Quality-Gate Hooks in `.claude/settings.json`
- **Severity:** Medium
- **Category:** Permissions & Mechanical Gate Enforcement
- **Affected Files:** `.claude/settings.json` (lines 1–13)
- **Observed Problem:**
  1. `.claude/settings.json` allows `Bash(cas :*)`, `Bash(cas task:*)`, `Bash(cas search:*)`, `Bash(cas add:*)`, which do not match `wsl /home/hp/.local/bin/cas ...` invocations on Windows.
  2. No `TeammateIdle` or `TaskCompleted` hooks (documented in `.claude/plugins/claude-team-orchestration/skills/error-handling/SKILL.md`) are configured.
  3. On Windows, split-pane `swarm:` modes (`tmux`, `iTerm2`) are unsupported in Windows Terminal / VS Code integrated terminal, forcing `in-process` mode—a constraint not noted in `SETUP.md`.
- **Impact:** Gate 2 (`NEEDS REVIEW`) and Gate 3 (`APPROVED`) rely purely on prompt compliance with zero automated verification; Windows users are unaware of `in-process` fallback behavior.
- **Acceptance Criteria:**
  - Align `permissions.allow` with actual portable CLI commands (or remove unused `cas` rules if `cas` runs solely via MCP).
  - Add lightweight `TaskCompleted` / `TeammateIdle` hooks (or validation scripts) to check test execution and `tasks/<department>.md` updates.
  - Document Windows `in-process` `teammateMode` behavior in `SETUP.md`.

---

## Low Issues (Repository & Encoding Hygiene)

### ISSUE-013: Repository & Git Packaging Artifacts (`C/`, Nested `.git`, `.gitignore` Gap)
- **Severity:** Low
- **Category:** Repository Hygiene
- **Affected Files / Paths:**
  - `C\Users\hp\.local\bin\CLAUDE.md` (stray directory at repo root with mangled Unicode colon `\uf03a`)
  - `.claude/plugins/claude-team-orchestration/` (contains nested `.git/`, tracked in parent index as a gitlink without `.gitmodules`)
  - `.gitignore` (missing `.claude/settings.local.json`)
- **Observed Problem:**
  1. A stray `C/Users/hp/.local/bin/CLAUDE.md` folder exists in the project root due to a prior Windows/WSL path mangling error.
  2. `.claude/plugins/claude-team-orchestration` is a nested Git repository tracked as a gitlink without a `.gitmodules` file, meaning fresh clones may check out an empty directory for the plugin.
  3. `.claude/settings.local.json` is present on disk and not explicitly listed in `.gitignore`.
- **Impact:** Broken or incomplete plugin checkout on `git clone`; stray invalid-character folder on Windows/NTFS; risk of committing user-local settings.
- **Acceptance Criteria:**
  - Delete the stray `C/` directory tree.
  - Remove `.claude/plugins/claude-team-orchestration/.git` and commit the plugin as normal tracked repository files (or convert it into a valid `.gitmodules` submodule).
  - Add `.claude/settings.local.json` (and `.mcp.local.json` if adopted) to `.gitignore`.

### ISSUE-014: UTF-8 Mojibake Encoding Corruption in 10 Agent Files
- **Severity:** Low
- **Category:** File Encoding / Readability
- **Affected Files (10):**
  - `.claude/agents/design-design-bridge.md`
  - `.claude/agents/design-ui-ux-tester.md`
  - `.claude/agents/elite-ai-engineer.md`
  - `.claude/agents/mkt-growth-loops.md`
  - `.claude/agents/orch-multi-agent-coordinator.md`
  - `.claude/agents/orch-workflow-orchestrator.md`
  - `.claude/agents/plan-scrum-master.md`
  - `.claude/agents/rebel-lead-ponder-auditor.md`
  - `.claude/agents/rebel-surgeon-reviewer.md`
  - `.claude/agents/sec-ad-security-reviewer.md`
- **Observed Problem:**
  These files contain double-encoded UTF-8 sequences (e.g., `â€”` instead of `—`, `â†’` instead of `→`).
- **Impact:** Minor token overhead and degraded readability in agent system prompts.
- **Acceptance Criteria:**
  - Normalize all `.claude/agents/*.md` files to clean UTF-8 (replacing mojibake sequences with standard punctuation/ASCII or clean UTF-8 characters).

---

## Appendix: Verified Inventory Metrics

- **Total agent files:** `51` (100% match between filename, `ORG_CHART.md`, and YAML `name:`)
- **Total lines across `.claude/agents/*.md`:** `12,189`
- **Model distribution:** `sonnet` (24), `inherit` (19), `haiku` (7), `MISSING` (1: `mkt-growth-loops.md`)
- **Boilerplate prevalence:**
  - `context-manager` references: `47 / 51`
  - Hardcoded dummy JSON payloads: `44 / 51`
  - `"Integration with other agents:"` sections: `45 / 51`
  - Fabricated `"Delivery notification:"` examples: `36 / 51`
  - Company workflow references (`tasks/<dept>.md`, `TASKS_MASTER.md`, `LOG.md`, `NEEDS REVIEW`): `0 / 51`
