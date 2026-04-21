# Observability

V4.3 adds two commands and one hook for visibility into squad usage and installation health. V5.0 Phase 4 adds the [[Dashboard]] — a read-only visual surface that reads the same telemetry as `/squad-metrics`.

---

## `/squad-metrics` — usage summary from telemetry

Aggregates events recorded by `hooks/squad-telemetry.js` into a summary by period (week / month / all) and optionally by project.

### Usage
```
/squad-metrics                          # default: last month, all projects
/squad-metrics --period week            # last 7 days
/squad-metrics --project GSD-CIC        # filter to one project
/squad-metrics --json                   # structured output for piping
```

### What gets tracked
- **Command invocations** — `/review`, `/review-auto`, `/fleet`, `/ui-iterate`, `/handoff`, `/ship` (inferred from Agent dispatches and output-file writes)
- **Verdicts** — APPROVE / CONDITIONAL APPROVE / REVISE / BLOCK from Nando; CONFIRM / CHALLENGE from Emily
- **Auto-fix outcomes** — per-worker SUCCESS, MULTI-FILE, NOT FOUND, UNEXPECTED ERROR
- **Auto-fix rounds** — detected via `chore(auto-fix): round N` commit messages
- **Fleet shard completion** — detected via `git worktree remove fleet-wt<N>` commands
- **Finding overturned** (V5.0) — when Nando dismisses a reviewer's finding as a false positive and emits the `- REVIEWER: <agent> | CLASS: <class> | FINDING: <brief>` tag. Feeds `/squad-report` false-positive aggregation; reviewers overturned on the same class 3+ times get flagged for prompt refinement. See [[Self Improving Squad]] for the format contract.

### Sample output
```
# Review Squad — Metrics (month)

## Invocations
| Command | Count | % of total |
|---|---|---|
| /review | 47 | 42% |
| /review-auto | 22 | 20% |
| /ship | 18 | 16% |
...

## Signals
- /review-auto cutting round count: yes (64% of REVISEs close in 1 auto-fix round)
- /fleet usage: infrequent (6 invocations in 30 days)
```

The Signals section interprets the numbers — whether V4.2 commands are being adopted, whether the closed-loop is working, which projects have high verdict churn.

### Data location
`~/.claude/projects/<sanitized-cwd>/memory/squad-metrics.jsonl` — one JSON per line, append-only.

### Telemetry hook wiring
The hook is `node ~/.claude/hooks/squad-telemetry.js` wired as a PostToolUse entry in `~/.claude/settings.json`. Wired automatically if you install via the plugin (V4.2+); manually if using the pre-plugin setup.

---

## `/squad-health` — installation integrity audit

Checks that every expected agent, command, hook, rule, and pattern file is present and correctly wired. Catches drift when something stops working without a clear cause.

### Usage
```
/squad-health                # failures only
/squad-health --verbose      # include passing checks
/squad-health --fix          # auto-repair safe items (never touches settings.json)
```

### What gets checked
- **Agent files** — all 29 canonical agents present with valid frontmatter
- **Commands** — all 21+ canonical commands present with valid frontmatter
- **Project-rules** — `commit-hygiene.md`, `dev-environment.md` present
- **Squad-patterns** — 4 pattern files present (V4.3+)
- **Hooks** — all 4 hook files present AND referenced in `settings.json` PostToolUse
- **Templates** — `ship-presentation.html` present
- **settings.json validity** — JSON parses cleanly
- **Project-local state** — `.review-squad/<project>/` structure exists when in a repo; `.review-squad/` in `.gitignore`
- **Version drift** — local `~/.claude/review-squad-version` vs upstream SHA via GitHub API
- **gh auth** — active account reported; push-target mismatch warned

### Sample output
```
# Review Squad — Health Check

## Failures (4)

- [ ] MISSING: `~/.claude/hooks/squad-telemetry.js`
      Fix: /update-reviewsquad
- [ ] settings.json hook: squad-telemetry.js not referenced in PostToolUse
      Fix: add the hook entry manually (see Review Hook wiki page)
- [ ] Outdated: local at abc1234, latest at def5678 (3 commits behind)
      Fix: /update-reviewsquad
- [ ] gh auth: active account BrandedTamarasu-glitch; squad repo is Corye-CIC
      Fix: gh auth switch --user Corye-CIC before pushing

Summary: 4 failures, 28 passing.
```

### Auto-fix behavior
With `--fix`, the command:
- Creates missing `.review-squad/<project>/` directories
- Adds `.review-squad/` to `.gitignore` if absent

Never auto-fixes:
- Missing agents / commands / hooks → directs to `/update-reviewsquad`
- Settings.json changes → user fixes manually (the file is too load-bearing for silent edits)
- Version drift → directs to `/update-reviewsquad`
- gh auth state → directs to `gh auth switch`

After auto-fix, re-runs checks and reports remaining failures.

---

## When to use which

| Symptom | Command |
|---|---|
| &ldquo;Something about the squad feels off&rdquo; / something stopped working | `/squad-health` |
| &ldquo;Is `/review-auto` actually saving round time?&rdquo; | `/squad-metrics --period month` |
| &ldquo;Which projects get the most BLOCKs?&rdquo; | `/squad-metrics` and check the Top projects table |
| Fresh install or after `/update-reviewsquad` ran | `/squad-health --verbose` to confirm everything is in place |
| Investigating whether a V4.2+ command is worth keeping | `/squad-metrics --project <name>` per project, look at invocation count and adoption signal |

## Data retention

`squad-metrics.jsonl` grows forever. For long-running setups, archive older logs manually:
```bash
gzip ~/.claude/projects/<old-project>/memory/squad-metrics.jsonl
```
`/squad-metrics` doesn't automatically prune — the signal value is in the long tail.
