# Persistent Memory

PM Cory maintains squad memory in `.review-squad/<project-name>/` — a gitignored local directory that survives across sessions and accumulates project knowledge over time.

---

## Memory Files

| File | Purpose | Updated by |
|------|---------|-----------|
| `codebase-map.md` | Living architecture map | Every review cycle |
| `learnings.jsonl` | Append-only log of findings (one JSON object per line) | Every review |
| `patterns.md` | Project patterns to follow; anti-patterns to flag | As discovered |
| `review-history.md` | Summary of past reviews with verdicts and key findings | Every review |
| `agent-notes/<agent>.md` | Per-agent knowledge files (e.g. `jared.md` for security notes) | As agents surface project-specific knowledge |
| `current-discussion.md` | Output of the most recent `/discuss` run | `/discuss` |
| `current-research.md` | Output of the most recent `/research` run | `/research` |
| `current-plan.md` | Output of the most recent `/plan` run | `/plan` |
| `current-brief.md` | Output of the most recent `/consult` run | `/consult` |

---

## How It Compounds

**Session 1:** Squad learns the basic codebase structure.

**Session 3:** PM Cory recalls that the project uses repository pattern for all DB access, that Jared flagged a recurring N+1 in the user loader, and that the team prefers explicit error types over generic exceptions.

**Session 10:** PM Cory surfaces a pattern from six sessions ago when you're about to repeat a mistake. The squad's review is tailored to your project's specific conventions, not generic best practices.

---

## What Gets Stored

PM Cory persists:
- Architectural decisions and their rationale
- Recurring issues that appeared in multiple review cycles
- Project-specific patterns (naming conventions, file structure, preferred libraries)
- Anti-patterns that keep appearing
- Agent-specific notes (e.g. Jared's security observations about this codebase)
- Review verdicts and what caused REVISE/BLOCK outcomes

---

## What Doesn't Get Stored

- Application code (only observations about it)
- Secrets, credentials, or sensitive values
- Ephemeral task details from a single session

---

## gitignore

`.review-squad/` must be in your project's `.gitignore`. This is local session state — not portable across team members and not suitable for version control:

```gitignore
.review-squad/
```

The `/review` command checks and adds this automatically if missing.

---

## Resetting Memory

To clear memory for a project:
```bash
rm -rf .review-squad/<project-name>/
```

To clear all projects:
```bash
rm -rf .review-squad/
```

The squad rebuilds from scratch on the next run.
