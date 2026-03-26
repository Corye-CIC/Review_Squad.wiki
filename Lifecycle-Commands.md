# Lifecycle Commands

The squad operates across 7 lifecycle commands that form a linear pipeline:

```
/discuss → /research → /plan → /consult → /implement → /review → /ship
```

Each phase produces artifacts that the next phase consumes automatically. You can enter at any point — see [[Workflow Guide]] for shortcuts.

---

## `/discuss` — Problem Exploration

**Agents:** Emily (leads), PM Cory

**You provide:** A description of what you want to build or the problem to solve.

**What happens:**
- Emily asks structured questions one at a time — requirements, constraints, success criteria, edge cases, accessibility needs
- PM Cory loads prior learnings from `.review-squad/` and challenges assumptions
- Together they produce a clear problem definition

**Output:** Discussion summary saved to `.review-squad/<project>/current-discussion.md`

**When to use:** Any complex feature where requirements aren't fully clear. 10 minutes of discussion saves hours of rework when the squad builds the wrong thing.

---

## `/research` — Technology & Pattern Research

**Agents:** Emily (leads), PM Cory

**You provide:** Nothing extra — reads the discussion output automatically.

**What happens:**
- Emily investigates technology options, existing patterns in the codebase, prior art, and alternative approaches
- PM Cory surfaces relevant history and challenges the recommended approach
- Produces a research summary with a clear recommendation

**Output:** Research findings saved to `.review-squad/<project>/current-research.md`

**When to use:** Integrating unfamiliar APIs, choosing between libraries, or building something the codebase has no existing pattern for. Skip for routine features.

---

## `/plan` — Implementation Planning

**Agents:** Emily (leads), PM Cory

**You provide:** Nothing extra — reads discussion and research outputs.

**What happens:**
- Emily creates a structured implementation plan with phases, file assignments, success criteria, accessibility requirements, and risk assessment
- The plan is what Emily checks against during the final review — skipping it means a lighter-touch final review

**Output:** Plan saved to `.review-squad/<project>/current-plan.md`

**When to use:** Medium to large features. The plan feeds directly into the Implementation Brief in `/consult`.

---

## `/consult` — Architecture & Scope Division

**Agents:** FC, Jared, Stevey, PM Cory (parallel) → Nando

**You provide:** A task description, or nothing if a plan exists (loaded automatically).

**What happens:**
- **FC** proposes architecture, data models, naming conventions, interfaces
- **Jared** audits existing systems, defines security requirements, plans auth/validation approach
- **Stevey** designs UI components and maps microservice data flows
- **PM Cory** loads prior learnings, challenges assumptions, proposes scope division
- **Nando** resolves conflicts and produces the **Implementation Brief**

**Output:** Implementation Brief saved to `.review-squad/<project>/current-brief.md`

**The Implementation Brief contains:**
- Architecture decision
- Wave 1 / Wave 2 scope assignments per agent
- Shared interfaces with exact type signatures
- Security requirements
- Quality gates
- UX/connectivity requirements
- Conflict resolutions
- Coordination notes

**When to use:** Before any multi-agent implementation. Read the brief before running `/implement` — if the scope division looks wrong, modify it.

---

## `/implement` — Parallel Agent Coding

**Agents:** FC, Jared, Stevey (parallel in waves) + Emily (parallel test design) + PM Cory (coordination) + Nando (oversight)

**You provide:** Nothing — loads the brief automatically.

**What happens:**
- **Wave 1** runs first: foundations — data models, auth, shared types (typically FC + Jared)
- **Wave 2** runs in parallel after Wave 1 interfaces are verified: all assigned agents
- **Emily** designs validation tests in parallel with Wave 2 — Playwright E2E tests if installed, automated + manual test checklists otherwise. Tests map to every success criterion from the plan.
- **PM Cory** coordinates, manages shared interfaces between agents, resolves file conflicts, persists learnings
- **Nando** spot-checks integration after all waves complete, verifies Emily's tests reference real implementation

**Output:** Working code committed atomically by each agent, validation tests ready for `/review`, integration report

**Key guarantee:** The brief assigns files so no two agents touch the same file in the same wave. Emily writes only to the test directory.

---

## `/review` — 6-Agent Code Review

**Agents:** FC, Jared, Stevey, PM Cory (parallel) → Nando → Emily

**You provide:** File paths, a git ref, or nothing (reviews all uncommitted changes).

```
/review                              # all uncommitted changes
/review src/auth.ts src/routes.ts    # specific files
/review HEAD~3                       # since 3 commits ago
/review main..HEAD                   # branch diff
```

**What happens:**
- **FC** reviews code quality, design, patterns, naming, DRY
- **Jared** reviews security, efficiency, reuse
- **Stevey** reviews frontend quality (if applicable) + microservice connectivity (always)
- **PM Cory** loads context, challenges assumptions, cross-links findings, persists learnings
- **Nando** synthesizes all findings → **APPROVE / REVISE / BLOCK**
- **Emily** runs E2E validation tests, executes pressure scenarios, checks plan adherence and accessibility → **CONFIRM / CHALLENGE**

**Output:** Consolidated verdict with tiered findings. Fix and re-run until APPROVE + CONFIRM.

**Thin mode:** For ≤2 files with no frontend content, only FC and Jared are spawned (plus Nando + Emily). Avoids spawning 6 agents for trivial changesets.

---

## `/ship` — PR + Presentation + CI

**Agents:** Emily, PM Cory → Orchestrator (PR + CI)

**You provide:** Optional PR title/description, or nothing (Emily infers from commits).

**Requirements:** Must have APPROVE + CONFIRM from a recent `/review` run.

**What happens:**
1. **Emily** generates stakeholder-facing JSON — headline, summary, capabilities (new/enhanced/fixed), before/after, impact, accessibility notes
2. **PM Cory** generates developer-facing JSON — files changed, test results, architecture notes, review verdict, risks mitigated
3. Orchestrator assembles a self-contained HTML presentation
4. Creates PR with meaningful body derived from agent content
5. Monitors CI inline (~5 min), falls back to an async watcher script for slow pipelines
6. Auto-routes CI failures to FC/Jared for resolution (max 3 attempts)

**Output:** Merged-ready PR, HTML presentation in `.review-squad/<project>/presentations/`, green CI (or clear escalation)

> **Warning:** `/ship` pushes code and creates PRs. Only invoke when ready to go to remote.

---

## `/agent-chat:on` and `/agent-chat:off` — Agent Chat Server

These are utility commands, not part of the lifecycle pipeline. They control the real-time chat server agents broadcast to during squad runs.

```
/agent-chat:on     start the server (ports 4000 + 4001)
/agent-chat:off    stop the server
```

Once the server is up, open `http://127.0.0.1:4001` to watch the dashboard. Agents broadcast phase milestones, key decisions, and progress notes in real time.

See [[Agent Chat]] for full details.
