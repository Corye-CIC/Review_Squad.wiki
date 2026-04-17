# Lifecycle Extensions

Five commands added in V4.2 that extend the core lifecycle without replacing it. They compose with `/discuss → /research → /plan → /consult → /implement → /review → /ship` and participate in the same squad persistent state (`.review-squad/<project>/`).

---

## `/handoff` — Session State Snapshot

**Purpose:** Capture the current session state into `.claude/handoff.md` so a future session can resume cleanly after context exhaustion or `/clear`.

**What it captures:** Branch, PR, last commit, what's done this session, what's pending (from latest Review Squad verdict), validation status (typecheck/lint/tests), concrete next action, files most recently touched.

**Auto-invocation:** `/review` calls `/handoff` automatically on REVISE or BLOCK when context is constrained or the blocker list is substantial. The user gets both a verdict and a resumable snapshot from one command.

**Usage:**
```
/handoff                              # derives title from last commit
/handoff "auth middleware rewrite"    # explicit title
```

**Output:** `.claude/handoff.md` (rolling — each run overwrites). Command ensures `.gitignore` excludes it.

**Gotchas:**
- Rolling snapshot, not append. Rename prior handoff if you need to preserve it.
- Writes to the cwd's `.claude/`. If you're in a worktree, goes there, not the main repo.

---

## `/review-auto` — Closed-Loop Auto-Fix

**Purpose:** Compress the review → fix → re-review cycle. After `/review` returns REVISE, most findings are trivial (formatting, unused imports, missing guards). `/review-auto` automates those via squad implement agents, preserving the review discipline on everything risky.

**Flow:**
1. Runs `/review`
2. Classifies findings by tier (NIT / MUST-FIX-SAFE / MUST-FIX-RISKY / BLOCKER) and source reviewer (FC / Jared / Stevey / PM Cory / Nando)
3. Prompts user to confirm auto-apply of NIT + MUST-FIX-SAFE items
4. Dispatches the matching squad implement agent per finding (FC-flagged → `father-christmas-implement`, Stevey-flagged → `stevey-boy-choi-implement`, etc.)
5. Validation gate: typecheck + lint with timeouts, <10 file limit, no new untracked files
6. Commits auto-fixes as dedicated `chore(auto-fix): round N` commit
7. Re-runs `/review`
8. Iteration cap 2 (max 3 via `--max-iterations 3`)

**Hard safeguards:** Never touches `migrations/`, `*.env*`, secrets, `package.json` dependencies. Never force-pushes. Jared-flagged items always surface to user, never auto-apply.

**Agent pre-check:** Step 1.5 verifies the four expected implement agents are installed. If any are missing, user picks replacements from installed agents or chooses `skip` (which forces affected findings to MUST-FIX-RISKY).

**Usage:**
```
/review-auto                      # full run, default 2 iterations
/review-auto --dry-run            # classify, show table, don't apply
/review-auto --max-iterations 3   # allow up to 3 rounds
```

**Output:** `review-history.md` gets a round-N entry; auto-fix commits land on branch; if still REVISE after iteration cap, remaining items surface for human judgment.

---

## `/fleet` — Parallel Worktree Orchestration

**Purpose:** Decompose a phased refactor into independent shards, run them in parallel worktrees, merge sequentially with validation. Collapses multi-session refactors into one autonomous run.

**Inputs:** A phased markdown spec (one `## Phase N: <title>` header per shard, with `**Target agent:**` and `**Files:**` metadata).

**Flow:**
1. Parse spec, validate phase independence (no file overlap)
2. Port pre-flight — kill prior fleet leftovers, prompt for unknown processes
3. Create N worktrees (max 10) with isolated per-worktree Postgres DB (`gsd_wt1`, `gsd_wt2`, ...)
4. Link `.review-squad/` via symlink so PM Cory context is shared
5. Dispatch squad implement agents in parallel, one per worktree, scoped to one phase
6. Workers commit to their shard branches; never run dev services, never merge
7. Main worktree sequentially rebase-merges each shard with typecheck/lint validation between merges; auto-resolves trivial conflicts via prettier; stops on non-trivial
8. Auto-invokes `/review` on the merged range (Step 6.5)
9. Teardown successful shards (worktree + branch + DB)

**Constraints:**
- Only ONE worktree can run dev services at a time — ports are NOT offset. Fleet enables parallel AGENT work (edits, unit tests), not parallel SERVICE operation.
- Requires Postgres admin privilege (CREATEDB).
- Non-trivial merge conflicts halt the chain; remaining shards stay in worktrees for inspection.

**Usage:**
```
/fleet --spec refactor.fleet.md --shards 3
/fleet --spec spec.md --dry-run               # show decomposition only
/fleet --spec spec.md --shards 5 --keep-on-failure
```

---

## `/ui-iterate` — Test-Driven Theme Iteration

**Purpose:** Convert subjective theme tuning into measurable optimization. Each round, `stevey-boy-choi-implement` proposes N palette variants. Each gets applied to the theme file, fitness suite runs (Playwright visual snapshot + axe-core accessibility + WCAG contrast + palette-proximity), composite score computed (weighted sum), top 3 feed next round.

**Bootstraps on first run:** Playwright `toHaveScreenshot` setup, `@axe-core/playwright` install, fitness test suite at `tests/ui-fitness/`. Reference screenshot captured from current state (or user-provided via `--reference`).

**Composite weights:** contrast 0.35, palette proximity 0.25, visual diff 0.15, axe violations 0.25.

**Safety:** Reverts theme file to baseline at the end. User applies the winning variant manually from the report's palette diff.

**Usage:**
```
/ui-iterate --theme apps/backoffice/src/theme/core/palette.ts --variants 5 --rounds 2
/ui-iterate --theme theme.ts --target-palette "#7BC96F,#239A3B,#196127"
/ui-iterate --theme theme.ts --dry-run
```

**Output:** `.review-squad/<project>/ui-iterations/<date>.md` with ranked top 3 + all-rounds table. Emily and Stevey review agents read this during `/review` when theme tokens are in the diff.

**Conflicts with `/fleet`** — only one process can run dev services at a time.

---

## `/sync-upstream` — Squad Meta-Work Sync

**Purpose:** Automate the `cp → git add → git commit → git push` flow for changes to the squad itself. When you edit a command or agent in `~/.claude/` and want to ship it to the upstream Review_Squad repo, `/sync-upstream` detects changed files, copies to the clone at `~/Claude/Work/Review_Squad/`, commits with an auto-generated message, and pushes.

**Handles:**
- Account switching — temporarily activates the Corye-CIC gh account for pushes to this repo, switches back after
- Upstream freshness — fetches + fast-forwards before copying; aborts on divergence
- File scope — covers `agents/`, `commands/` (incl. subdirs), `project-rules/`, `templates/`, `hooks/`
- Never force-pushes. Never `git add .` — stages by name.

**Usage:**
```
/sync-upstream                        # full: detect, copy, commit, push
/sync-upstream --dry-run              # show what would sync
/sync-upstream --no-push              # copy + commit locally only
/sync-upstream --message "fix: ..."   # custom commit message
```

For the **pull** direction (upstream → `~/.claude/`), use `/update-reviewsquad` instead.

---

## When to use which

| Situation | Command |
|---|---|
| Context running low mid-session | `/handoff` (or `/review` auto-invokes it on REVISE) |
| `/review` came back REVISE, most findings look trivial | `/review-auto` |
| Refactor spans 3+ independent phases, wants parallel execution | `/fleet` |
| Theme needs tuning and current approach is eyeballing | `/ui-iterate` |
| Just edited a command in `~/.claude/`, want it on GitHub | `/sync-upstream` |
