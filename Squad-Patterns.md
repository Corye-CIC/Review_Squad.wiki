# Squad Patterns — Cross-Project Memory

V4.3 introduces a global pattern library at `~/.claude/squad-patterns/` that PM Cory reads during `/plan`, `/consult`, and `/review`. Patterns recurring across 2+ projects graduate here from per-project `.review-squad/<project>/agent-notes/`.

Synced via `/update-reviewsquad` alongside agents, commands, and hooks.

---

## Files

### `recurring-blockers.md` — Tier A domain patterns

High-severity blocker classes that appear in multiple projects. Each pattern includes:
- Citations to the projects and files where the pattern was observed
- Typical severity classification (BLOCKER vs REVISE)
- Plan-time preemption instructions (for PM Cory during `/plan`)
- Implement-time checks (for FC, Jared, Stevey during `/implement`)
- Review-time checks (for reviewers during `/review`)

V4.3 seeded three patterns:
1. **Type safety & schema mismatches** — Drizzle/TypeScript/SQL/API contracts diverge, causing silent data corruption
2. **Unimplemented / promised-but-missing features** — spec declares functions/stats/constants that never get implemented
3. **Null-safety & error-path gaps** — code assumes non-null or throws when reality is null or silent-false

Seeded from campaign-management, llama.cpp, and SubAgents review data.

### `tooling-patterns.md` — Tier B agent-orchestration patterns

Patterns specific to building or reviewing the Review Squad itself (or similar agent systems). Applies when the subject under review IS the squad, not normal application code.

V4.3 seeded four patterns:
1. **Agent mode-specificity** — instructions leaking between modes (consult/implement/review)
2. **Cold-start edge cases** — commands assuming squad state exists when it doesn't
3. **Output routing gaps** — agent writes to one path, consumer reads from another
4. **Prescriptive vs descriptive rules** — voice profiles only work as must-appear-per-turn RULES, not "tends to"

### `verdict-trends.md` — verdict distribution by project type

Baseline expectations so reviewers can calibrate severity and PM Cory can set plan-time expectations.

| Project type | Typical verdict distribution |
|---|---|
| Schema / migration heavy | BLOCK 35% / REVISE 45% / APPROVE 20% |
| Low-level systems | BLOCK 25% / REVISE 30% / APPROVE 45% |
| Agent tooling / meta-work | BLOCK 10% / REVISE 50% / APPROVE 40% |
| UI / theme work | BLOCK 5% / REVISE 30% / APPROVE 65% |

Also documents anomaly patterns (first-pass APPROVE on schema change, non-converging REVISE loops, BLOCK on tooling) and the recommended action for each.

### `auto-fix-patterns.md` — classification rules for `/review-auto`

Defines which finding classes route to NIT (auto-fix, high success), MUST-FIX-SAFE (auto-fix, tighter guardrails), MUST-FIX-RISKY (always surface), BLOCKER (always surface with recurring-blocker class reference).

Decision flow encoded for `/review-auto` Step 2. As `squad-metrics.jsonl` accumulates, `/squad-learnings` (future) will refine the classifications based on observed success rates.

---

## How PM Cory uses the library

All three PM Cory modes (`pm-cory-early` for discuss/research/plan, `pm-cory-consult`, `pm-cory-review`) were updated in V4.3 to check `~/.claude/squad-patterns/` alongside per-project context.

**During `/plan`:** PM Cory recognizes project type and applies the relevant recurring-blocker preemption. A schema-heavy plan gets required sections (consumer audit, Error Paths); a low-level-systems plan gets "what could silently go wrong" requirements.

**During `/consult`:** PM Cory checks recurring-blockers and tooling-patterns; cites by name when the consult scope matches a known pattern.

**During `/review`:** When a reviewer surfaces a finding that matches a global pattern, PM Cory references the pattern in the challenge/synthesis output (e.g., "This hits recurring-blocker #3 Null-Safety & Error-Path Gaps — see `~/.claude/squad-patterns/recurring-blockers.md`"). Strengthens the receipt and teaches the pattern simultaneously.

---

## Promotion criteria

A pattern graduates from per-project agent-notes to global squad-patterns when it meets all of:
1. Flagged as BLOCKER or high-severity REVISE
2. Appeared in **2+ distinct projects** (not just 2 instances in one)
3. Has a concrete citation (file:line or spec reference) in each project
4. Has a general-purpose plan-time or review-time check that would preempt future instances

Future: `/squad-learnings` (monthly cron) will automate the promotion analysis once telemetry has accumulated. V4.3 seeded manually from review-history data.

---

## Tier separation

**Tier A (`recurring-blockers.md`)** applies when reviewing normal application code — domain bugs, schema drift, error handling. Every project benefits.

**Tier B (`tooling-patterns.md`)** applies only when reviewing agent-orchestration tooling (the Review Squad itself, or similar systems). Most projects don't need Tier B; keep it separate so reviewers don't over-apply tooling concerns to domain code.

Both tiers are loaded globally, but reviewers decide per-diff whether to reference Tier B.
