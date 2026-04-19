# Diff Classifier and Chunking

V5.0 Phase 1 adds three modes to `/review` that make it scale: a pre-filter classifier, per-chunk review for large diffs, and per-commit incremental review.

---

## Step 0.5 &mdash; Diff classifier

Before spawning any reviewers, `/review` classifies the diff into one of four routing modes. Routes are picked by path pattern first, then change-size fallback.

### Modes

| Mode | Trigger | Roster |
|---|---|---|
| **skip-mode** | Docs-only (`.md`, `.txt`, `docs/`, `README*`), no `src/` / `lib/` / `apps/` / `packages/*/src/`, ≤ 200 lines | None &mdash; exit cleanly, no squad spawn |
| **thin-mode** | Test-only (`*.test.ts`, `*.spec.ts`, `tests/`, `__tests__/`, `e2e/`), OR lockfile/version bump, OR ≤ 2 files + ≤ 50 lines + no frontend | Jared + FC only |
| **full-mode** | Default | FC + Jared + Stevey + PM Cory |
| **deep-mode** | Migrations (`migrations/`, `*.sql`, `schema/`), auth (`auth*`, `passport*`, `session*`, `oauth*`, `login*`, `token*`), crypto (`crypto*`, `jwt*`, `password*`, `permission*`, `rbac*`), CSP/CORS/cookie config, commits mentioning security | Full squad + Jared audit pass |

Rules are checked top-down; first match wins. Deep-mode beats thin-mode when a single auth file is edited &mdash; high-risk trumps small-size.

### Override

```
/review --mode skip        # treat as docs-only
/review --mode thin        # FC + Jared only
/review --mode full        # standard squad
/review --mode deep        # escalate to audit pass
```

Use `--mode` when the heuristic routes wrong. The classifier is conservative but not infallible.

### CI delegation

When `CLAUDE_CODE_HEADLESS=1` is set (Phase 2 GitHub Actions wrapper, still pending), classification can delegate to `claude-haiku-4-5` with a 10-token max output &mdash; cheaper than spending an Opus call on routing. Interactive runs use orchestrator judgment (no separate Haiku round-trip).

---

## Step 3.6 &mdash; Large-diff chunking

At `FILE_COUNT > 30`, `/review` splits the review into chunks. Each chunk runs its own reviewer roster, and Nando synthesizes with an explicit cross-chunk pattern pass.

### Chunking strategy (in order)

1. **Monorepo detection.** Checks for `pnpm-workspace.yaml`, `lerna.json`, `turbo.json`, `nx.json`, `rush.json`. If found, groups files by workspace package &mdash; each package = one chunk.
2. **Path-segment fallback.** Groups by first-level path segment (`src/`, `apps/web/`, `apps/api/`, `lib/`, `migrations/`, `docs/`).
3. **Rebalance.** If any chunk still exceeds 30 files, split by second-level subdirectory.
4. **Cap.** Max 8 chunks per review. Merges the smallest adjacent chunks by file count when natural grouping exceeds 8.

Each chunk gets:
- Its own `<shared-files>` block (Step 3.5 context pre-loading scoped to that chunk)
- Its own Step 0.5 routing (a migrations chunk runs deep-mode even if the overall diff was full-mode)
- Chunks iterate sequentially; within each chunk, reviewers run in parallel

### Cross-chunk synthesis

Nando runs two passes when `CHUNKED=true`:

**Pass 1 &mdash; per-chunk verdict.** Standard process per chunk; presents as `Chunk <label>: <verdict> &mdash; <1-line summary>`.

**Pass 2 &mdash; cross-chunk pattern detection.** Looks for:
- Findings repeating across 3+ chunks (systemic issue, auto-promote to BLOCKER)
- Findings in one chunk whose root cause is in another (API chunk flags missing field; web chunk shows consumer assuming it exists)
- Architectural drift &mdash; chunks diverging on naming, error handling, data-shape conventions

A single chunk with a BLOCKER blocks the whole review. Systemic patterns across chunks are treated as more severe than isolated ones.

### Inheritance by `/fleet`

`/fleet` Step 6.5b invokes `/review <base>..HEAD` on the merged range. When a fleet run merges a large shard count, chunking fires automatically on the merged review &mdash; no fleet-side handling needed.

---

## Step 1.5 &mdash; Incremental mode

When the argument is a commit range and `--incremental` is set, `/review` enumerates commits and reviews each one separately with earlier-commit findings carried forward.

### Usage
```
/review HEAD~3..HEAD --incremental       # last 3 commits, one review each
/review main..HEAD --incremental         # every commit since branching from main
```

### What it catches that aggregate review misses

- **Regressions** &mdash; current commit undoes a fix from an earlier commit in the range
- **Repeated patterns** &mdash; same class of mistake recurs across commits (flags a coaching signal, not just a findings list)
- **Cross-commit incoherence** &mdash; architectural decisions implied by earlier commits conflict with the current commit

### Mechanics

For each commit SHA in order:
1. File set resets to `git diff --name-only $SHA^..$SHA`
2. Step 0.5 classifier re-runs (per-commit routing can differ from range-level routing)
3. Step 3.6 chunking re-evaluates (usually skipped &mdash; single commits rarely exceed 30 files)
4. Reviewers spawn with a `<prior-findings>` block listing earlier-commit findings and regression/repeat/incoherence directives
5. Nando runs per-commit; verdict stored keyed by SHA

At the end, aggregate verdict = weakest per-commit verdict. Emily's final review runs once against end-state, not per-commit.

### Cost guardrail

If the range has more than 10 commits, `/review` warns and uses `AskUserQuestion` to let the user pick: proceed, fall back to aggregate review, or abort.

---

## Classification examples

Walk-through of 10 diffs and how the classifier routes them:

| # | Diff | Mode | Why |
|---|---|---|---|
| 1 | `README.md` edit, 5 lines | skip | docs-only, under 200 lines |
| 2 | `package.json` version bump + `pnpm-lock.yaml` | thin | lockfile / version-only |
| 3 | `src/components/Button.tsx` + `Button.test.tsx`, 20 lines | full | frontend file present, thin requires no frontend |
| 4 | `migrations/20260418-add-user-table.sql` | deep | path matches `migrations/` |
| 5 | `src/auth/passport-strategy.ts` | deep | path matches `auth*` |
| 6 | `src/utils/format.ts`, 15 lines | thin | 1 file, ≤ 50 lines, no frontend |
| 7 | `tests/e2e/login.spec.ts` | thin | test-only path |
| 8 | 45 files across `apps/api/` + `apps/web/` | full + chunking | full-mode default; chunking fires at > 30 |
| 9 | `src/jwt/sign.ts` | deep | path matches `jwt*` |
| 10 | `docs/CHANGELOG.md`, 250 lines | full | skip requires ≤ 200 lines, thin requires ≤ 50 lines, falls through to full |

Case 10 is conservative-but-not-wrong &mdash; a 250-line changelog gets the full squad, which is overkill but safe. Use `--mode skip` if you know the content.
