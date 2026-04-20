# CI and Headless Squad

V5.0 Phase 2 (Theme A) ships the infrastructure to run the Review Squad on every PR without a human watching. A GitHub Actions workflow invokes `/review --ci` headlessly, a bash wrapper parses a structured verdict JSON, and a PR comment goes up with findings tagged by severity and reviewer.

---

## What's shipped

Four infrastructure files committed into the target repo plus `--ci` flags on two existing commands:

- `.github/workflows/review-squad.yml` — GitHub Actions workflow
- `.github/squad-budget.yml` — per-repo budget + mode + routing cap config
- `scripts/squad-pr-review.sh` — bash wrapper that invokes `claude -p`, parses JSON, posts the comment
- `docs/squad-json-schema.md` — v1 verdict JSON schema
- `/review --ci` flag (on the existing `/review` command)
- `/review-auto --ci --from-verdict-json <path>` flags (on the existing `/review-auto` command)

---

## The verdict JSON contract

`/review --ci` emits exactly one block at the end of stdout:

```
<squad-verdict-json>
{
  "schema_version": "1",
  "verdict": "APPROVE | CONDITIONAL_APPROVE | REVISE | BLOCK | SKIPPED | ABORTED",
  "summary": "...",
  "routing_mode": "skip-mode | thin-mode | full-mode | deep-mode",
  "nando": { "verdict": "...", "summary": "..." },
  "emily": { "verdict": "CONFIRM | CHALLENGE", "tests_run": true, "ci_skipped_reason": null },
  "findings": { "blockers": [], "must_fix": [], "recommended": [], "nits": [], "boyscout": [] },
  "overturned_findings": [],
  "chunking": { "chunked": false, "chunks": [], "strategy": null },
  "files_reviewed": [],
  "metadata": { "cost_estimate_usd": 0.42, "parse_warnings": [], "push_error": null, "..." },
  "reason": null
}
</squad-verdict-json>
```

Findings carry stable IDs (`B1`, `M1`, `R1`, `N1`, `BS1`). Class tags can be null when the orchestrator cannot extract a recognizable class from the reviewer's output — consumers MUST handle null. Full field reference in `docs/squad-json-schema.md`.

Consumer contract:

- Reject unknown `schema_version` — do not forward-compat-guess
- Treat absent optional fields as null, not errors
- Preserve `id` strings when re-emitting findings in PR comments
- Never mutate the emitted object — parse → transform → emit new

---

## The routing cap — `thin` is special

`.github/squad-budget.yml` declares a `routing_cap` with four values. One is special; the others are force-modes:

| Cap | Behavior |
|---|---|
| `thin` (default) | Classifier runs normally. Step 0.5d.1 CI cap downgrades `full-mode` to `thin-mode` for cost savings BUT preserves `deep-mode` for auth / migration / crypto paths. Recommended starting point. |
| `skip` | Force SKIPPED verdict on every PR. For pausing the squad without removing wiring. |
| `full` | Force full-mode on every PR. Deep-mode escalation DISABLED. |
| `deep` | Force deep-mode + Jared audit pass on every PR. Highest cost. |

The `thin` cap is the only setting where deep-mode still fires for security-sensitive diffs. Any other cap forces a single mode and turns off deep-mode escalation.

---

## PR comment anatomy

The squad's PR comment contains:

- **Header** — verdict icon + verdict label + 1-2 sentence summary
- **Emily E2E status** (when `tests_run: false`) — blockquote callout with the skip reason
- **Routing table** — mode, cost estimate, duration, files reviewed
- **Findings sections** — Blockers, Must fix, Recommended (visible); Nits, Boyscout (collapsed `<details>`)
- **Overturned findings** — collapsed section showing findings Nando dismissed as false positives, visibility into false-positive tracking
- **Footer** — `schema_version`, `mode`, `routing_cap` for audit

Each finding renders as:
```
- **[B1] Short title** — *reviewer-name* · `src/auth.ts:42` · `class-tag`
  Full detail (truncated at 600 chars; full text in workflow artifact).
```

The HTML comment marker `<!-- review-squad:verdict schema_version=1 -->` at the top of every squad comment lets other tooling distinguish squad output from other bot comments.

Follow-up comments from `/review-auto` (when `review-and-fix` mode is on) are posted separately with `phase=auto-fix` in the marker and a link back to the primary squad comment via captured URL.

---

## Cost behavior

Rough per-PR cost with `claude-opus-4-7`:

| Routing | Scenario | Estimate |
|---|---|---|
| `skip-mode` | Docs-only PR | ~$0.02 |
| `thin-mode` | 2-file bugfix, test-only | ~$0.15 |
| `full-mode` | Feature PR, 5-15 files | ~$0.60 |
| `deep-mode` | Auth / migration / crypto PR | ~$0.90 |
| Chunked (>30 files) | 4x multiplier | $1.50-$2.40 |

The wrapper pre-estimates cost from routing cap + diff size BEFORE spawning the squad. If the estimate exceeds `max_cost_per_pr_usd`, the run aborts with a `budget-exceeded` comment. This is a safety net, not a precise estimate — real billing is in the Anthropic console.

---

## Decision gate — three criteria, 5-PR window

Before advancing past shadow mode to gate mode, ALL three criteria must hold across 5 consecutive PRs:

1. **Verdict alignment.** Maintainer agrees with Nando's verdict within ±1 tier (APPROVE ↔ CONDITIONAL ↔ REVISE ↔ BLOCK) on 5/5.
2. **Cost discipline.** Median `cost_estimate_usd` ≤ 80% of `max_cost_per_pr_usd`.
3. **Zero silent failures.** No run that exits 0 but actually failed (claude crash mid-stream, stale verdict JSON, budget check bypassed).

If any criterion fails on any of the 5, restart the window — PR 6 becomes PR 1 of a fresh window. No rolling averages, no cherry-picking.

Same three criteria apply across the next 10 PRs for gate → full-cap advancement.

---

## Auto-fix (review-and-fix mode)

`mode: review-and-fix` is opt-in. When the verdict is REVISE or CONDITIONAL_APPROVE:

1. Wrapper numeric-gates: if any auto-fixable findings exist (nits + must_fix excluding hard-unsafe classes), invoke `/review-auto`
2. `/review-auto --ci --from-verdict-json <path>` runs with the pre-computed verdict (avoids double review)
3. Internal tier + source-reviewer classification applies — `/review-auto` is the real classifier, the wrapper gate is a pre-check
4. NIT + MUST-FIX-SAFE non-security findings auto-applied; MUST-FIX-RISKY and BLOCKER items surface for manual review
5. Commits as `chore(auto-fix): round N`; pushes to the PR branch via `${GITHUB_HEAD_REF}`
6. Workflow's skip-check detects the auto-fix subject on the next trigger and short-circuits, breaking the loop

**Hard-unsafe class vocabulary** (never auto-fixed regardless of tier):
```
sql-injection, auth, secret, token, jwt, permission,
rbac, crypto, password, csrf, xss, ssrf
```

Jared-flagged findings remain excluded at a separate source-reviewer check inside `/review-auto` — orthogonal to the wrapper's numeric gate.

---

## Two-sided install

Phase 2 has two independent surfaces:

1. **Target repo** — commits the 4 infrastructure files. No squad files in the repo tree.
2. **CI runner** — the workflow installs the full squad into `~/.claude/` on every run via `claude plugin install Review_Squad` (with repo-clone fallback).

The squad lives on the ephemeral runner for the duration of the job. Upgrading the squad globally upgrades CI for every consumer repo automatically; no downstream repo has to pull updates.

---

## Fork PRs

GitHub downgrades `pull_request` workflow permissions to read-only for forks. The squad still runs and emits a verdict JSON in the workflow logs and artifact, but:

- PR comment posting fails (read-only `GITHUB_TOKEN`)
- Auto-fix commits cannot push back to the fork

The follow-up comment's URL-capture falls back to plain text "(check the PR timeline above)" when posting failed — graceful degradation.

Fork-heavy repos should either accept log-only review for forks OR run the squad under `pull_request_target` with careful input validation. The latter trades safety for coverage.

---

## Troubleshooting

See [`commands/ci-wrapper.md`](https://github.com/Corye-CIC/Review_Squad/blob/main/commands/ci-wrapper.md) for the full setup guide, rollout sequence, and troubleshooting section. Most common issues on first wiring:

- Missing auth: set either `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` in repo secrets
- No verdict block found: the `/review` command file on the runner is out of date (plugin install failed silently)
- Schema version mismatch: a newer `/review` on the runner shipped `schema_version: 2` but the wrapper pins to `1` — update the wrapper to match
- Budget exceeded on every PR: `max_cost_per_pr_usd` is set too low for the repo's typical diff size
