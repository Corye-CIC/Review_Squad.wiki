# Self-Improving Squad

V5.0 Phase 1 ships the mechanics that let the squad learn from its own runs. Four pieces work together: pattern promotion, drift detection, false-positive tracking, and a monthly executive report that surfaces what to act on.

---

## `/squad-learnings` — pattern promotion from telemetry

Reads every `.review-squad/<project>/learnings.jsonl` file on the machine. Clusters findings by keyword affinity to the canonical patterns in `squad-patterns/recurring-blockers.md` and updates the **Seen in:** bullet list of matching patterns when a new project hits the thresholds.

### Usage
```
/squad-learnings                                # default: all-time, 2 projects / 3 occurrences
/squad-learnings --period month                 # window by learning date
/squad-learnings --min-projects 3               # tighter promotion bar
/squad-learnings --dry-run                      # preview writes
/squad-learnings --json                         # structured output
```

### What gets promoted vs surfaced

| Finding class | Action |
|---|---|
| Matches an existing canonical pattern AND appears in a project not yet listed | Auto-append project to `**Seen in:**` block — citation only, pattern text untouched |
| New cluster (no matching canonical) that passes the thresholds | Surface as `## Candidates for promotion` with citations and suggested classification — user decides whether to write a new section |
| Below thresholds | Skipped silently |

The command NEVER:
- Modifies pattern text
- Reorders sections
- Auto-appends new patterns to the canonical file

This keeps `squad-patterns/recurring-blockers.md` human-curated for text while letting citations grow automatically.

### Gates that have to line up

1. Learning text must be in `.review-squad/<project>/learnings.jsonl` (PM Cory writes these during `/plan`, `/implement`, `/review`)
2. Pattern keywords must match (keyword synonyms are inlined in the command — see the Gotchas in `commands/squad-learnings.md`)
3. 2+ distinct projects, 3+ total occurrences

Below any of these, a cluster sits in the candidate list rather than promoting.

---

## `/squad-drift` — canonical reference drift detection

The four canonical intelligence files (`father-christmas-craft.md`, `jared-security-intelligence.md`, `nando-intelligence.md`, `stevey-design-principles.md`) live in `agents/_shared/` and get pasted &mdash; with light adaptation &mdash; into the 14 consuming agent files. Over time the pastes drift when canonicals are updated and agent files lag.

### Usage
```
/squad-drift                                    # check all canonicals × all agents
/squad-drift --agent nando-review               # one agent only
/squad-drift --canonical father-christmas-craft # one canonical only
/squad-drift --threshold 60                     # looser similarity bar (default 70)
/squad-drift --json                             # structured output
```

### Per-section status

| Status | Meaning | Actionable |
|---|---|---|
| SYNCED | Agent body matches canonical verbatim | No |
| MODIFIED | Heading present, similarity ≥ threshold | No &mdash; expected adaptation |
| DRIFTED | Heading present, similarity < threshold | **Yes** &mdash; canonical has diverged |
| MISSING | Heading absent from agent | **Yes** &mdash; strict regression |

Scoring is line-set Jaccard: `shared_lines / union_lines`. Fast, transparent, and false-positive-tolerant.

### Canonical → agent mapping

| Canonical | Target agents |
|---|---|
| `father-christmas-craft` | `father-christmas-consult`, `father-christmas-implement`, `father-christmas-audit`, `father-christmas-review` |
| `jared-security-intelligence` | `jared-consult`, `jared-implement`, `jared-audit`, `jared-review` |
| `nando-intelligence` | `nando-consult`, `nando-implement`, `nando-review` |
| `stevey-design-principles` | `stevey-boy-choi-consult`, `stevey-boy-choi-implement`, `stevey-boy-choi-review` |

Exits 1 on actionable drift so CI can gate on it.

---

## False-positive tracking

When Nando dismisses a reviewer's finding as a false positive, he emits a structured tag line in his review output:

```
- REVIEWER: father-christmas | CLASS: n-plus-one | FINDING: loop iterates over fixed batches, not per-record; correctly O(n/batch)
```

`hooks/squad-telemetry.js` captures these as `finding-overturned` events. Format requirements:
- `CLASS` uses short hyphen-separated tags (`n-plus-one`, `missing-transaction`, `sql-injection`, `null-safety`, `dry-violation`, `missing-validation`, ...)
- Tags MUST be reused across reviews so telemetry can aggregate
- New tags are allowed when no existing tag fits &mdash; use it consistently thereafter

See `agents/nando-review.md` under `## Overturned Findings (telemetry)` for the exact format contract.

### Threshold

A reviewer getting overturned on the same class 3+ times across the telemetry window flags that agent's prompt for refinement. The flag surfaces in `/squad-report` with a representative finding so the target &mdash; a specific pre-flight gate or canonical section &mdash; is obvious.

---

## `/squad-report` — monthly executive summary

Single report that combines all five signals into one decision surface.

### Usage
```
/squad-report                    # default: month
/squad-report --period quarter   # 90 days
/squad-report --period all       # full history
/squad-report --no-drift         # skip live /squad-drift call
/squad-report --json             # structured
```

### Sections

1. **Activity** &mdash; invocation counts per command with trend vs. prior period (activates after 2+ runs via `.report-log.jsonl`)
2. **Verdicts** &mdash; Nando APPROVE/CONDITIONAL/REVISE/BLOCK, Emily CONFIRM/CHALLENGE
3. **Auto-fix effectiveness** &mdash; rounds-to-APPROVE distribution, worker success rates
4. **False positives (actionable)** &mdash; reviewer/class combinations above the 3-overturn threshold with representative findings and specific refinement targets
5. **Pattern library** &mdash; last `/squad-learnings` run, applied vs candidates, overdue flag if >60 days
6. **Drift** &mdash; top drifted agents from live `/squad-drift --json` invocation
7. **This-month priorities** &mdash; auto-derived from the data above, not a placeholder

### What the output is for

Monthly curation of agent prompts and patterns. Read the priorities section, take action, move on. The squad gets smarter at a steady cadence without the squad owner having to remember what to review.

---

## Data locations

| File | Written by | Read by |
|---|---|---|
| `.review-squad/<project>/learnings.jsonl` | PM Cory during `/plan` / `/implement` / `/review` | `/squad-learnings` |
| `~/.claude/projects/<sanitized-cwd>/memory/squad-metrics.jsonl` | `hooks/squad-telemetry.js` (PostToolUse) | `/squad-metrics`, `/squad-report` |
| `squad-patterns/recurring-blockers.md` | `/squad-learnings` (citations only) + human curation | PM Cory during reviews |
| `squad-patterns/.learnings-log.jsonl` | `/squad-learnings` self-log | `/squad-report` |
| `squad-patterns/.report-log.jsonl` | `/squad-report` self-log | `/squad-report` (trend column) |

`squad-patterns/` resolves to `./squad-patterns/` when running from the Review_Squad repo, otherwise `~/.claude/squad-patterns/`.
