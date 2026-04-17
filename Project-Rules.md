# Project Rules

V4.2 ships an opt-in `project-rules/` directory containing rule files that individual projects can reference from their `CLAUDE.md`. These are NOT auto-loaded globally — projects opt in only when the rules apply.

## Available rules

### `commit-hygiene.md`
Rules for clean commits: 72-char body line limit, prettier before staging, stale-import cleanup after export removal, never-commit list (`.env`, `*.pem`, secrets), one-logical-change-per-commit, conventional-commit message format.

**Enforced by `/ship` Step 1g** when the project's `CLAUDE.md` includes:
```
@~/.claude/project-rules/commit-hygiene.md
```

`/ship` runs the checks as the last gate before PR creation:
- Commit body line-length scan (hard gate — offers rebase/squash/skip options)
- Prettier final pass (soft gate — offers auto-fix via follow-up commit)
- Stale-imports scan after `export` removals (advisory only)

Override with `/ship --skip-hygiene` when you have a justified reason.

### `dev-environment.md`
Rules for worktree + multi-service projects: worktree verification before starting services, port-conflict checks with `lsof`, correct backgrounding (use separate Bash calls with `run_in_background: true`, not `&`), required-env checklist, workspace-scoped pnpm commands, service-responsive verification before reporting as running.

**Best paired with `/fleet`** — the two share the same assumptions about port coordination and DB isolation.

Opt in:
```
@~/.claude/project-rules/dev-environment.md
```

## Adding your own project rules

1. Create `<project>/.claude/rules/my-project.md` with your team's conventions
2. Reference from the project's `CLAUDE.md`:
   ```
   @.claude/rules/my-project.md
   ```
3. Or contribute a generally-useful rule to the squad by opening a PR against `project-rules/` in the upstream repo

## Why opt-in, not global?

Rules live in different layers. Some apply everywhere (TypeScript strict mode, no `any` — those belong in global `CLAUDE.md`). Some apply per-project (worktree discipline, commit hygiene — those belong in `project-rules/` and get referenced selectively).

Auto-loading everything bloats every session's context. Opt-in via `@`-reference keeps each session lean while making the rules easy to pull in when relevant.
