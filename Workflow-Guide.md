# Workflow Guide

## When to Use the Full Lifecycle

| Task Size | Start At | Skip |
|-----------|----------|------|
| Ad-hoc task (quick fix, one-shot review) | `/quick` | Everything |
| Bug fix (1–3 files) | Fix it, then `/review` | Everything before review |
| Small feature (3–10 files, single domain) | `/consult` → `/implement` → `/review` | discuss, research, plan |
| Medium feature (10+ files, multiple domains) | `/plan` → `/consult` → `/implement` → `/review` | discuss, research |
| Large feature (new system, multiple services) | Full flow from `/discuss` | Nothing |
| Quick review of existing changes | `/review` | Everything else |
| Ship after manual implementation | `/review` → `/ship` | Everything before review |

**Rule of thumb:** If you know what to build and how, skip to `/consult`. If you have the architecture but need the squad to write it, go straight to `/implement` with a brief. If you just want a quality check, go to `/review`.

---

## The Full Flow

### 1. `/discuss` — 10 minutes
Emily asks structured questions. You answer. Output: `current-discussion.md`.

Don't skip for complex features — requirements ambiguity found here costs nothing. Requirements ambiguity found in review costs hours.

### 2. `/research` — optional
Most useful for unfamiliar APIs, library choices, or novel patterns. Skip for routine features.

### 3. `/plan` — optional but valuable
Produces the plan Emily checks against in her final review. Skipping means lighter-touch final review with no plan adherence check.

### 4. `/consult` — architecture gate
Read the Implementation Brief before running `/implement`. If the scope division looks wrong, modify `current-brief.md` directly. The brief is the contract.

### 5. `/implement` — parallel coding
Don't interrupt while agents are running. PM Cory handles file conflicts. After completion, review the integration report before moving to `/review`.

### 6. `/review` — quality gate
Fix REVISE findings and re-run. Most features pass in 1–2 rounds. The hook will remind you at natural wrap-up points.

### 7. `/ship` — point of no return
Pushes code, creates PRs, auto-fixes CI. Only invoke when genuinely ready.

---

## Common Shortcuts

### "I just wrote some code, is it good?"
```
/review
```

### "Quick security check on these two files"
```
/review src/auth.ts src/middleware.ts
```
or
```
/quick check these files for security issues jared:review
```

### "Build this feature, I have a brief"
```
/implement
```
(Edit `current-brief.md` first to set scope)

### "Ad-hoc question for a specific agent"
```
/quick explain the N+1 risk in the user query jared:consult
```

### "Review + Nando synthesis"
```
/review
```
(Nando always synthesizes in `/review`)

### "One agent, no ceremony"
```
/quick fix the null check in UserService.ts fc:implement
```

---

## Efficiency Tips

1. **Don't re-run phases unnecessarily.** Each phase saves output. `/plan` reads from `/discuss` and `/research` automatically.

2. **The review hook is your friend.** It fires when you're about to commit or run tests. Let it remind you instead of tracking review timing yourself.

3. **Fix and re-review, don't argue.** If the squad says REVISE, fix and re-run `/review`. Don't spend time reasoning about whether to fix — just fix.

4. **Use file paths for focused reviews.** `/review src/auth.ts` is much faster than reviewing everything when you changed two files.

5. **PM Cory's memory compounds.** By the third review cycle, the squad knows your project's conventions, recurring anti-patterns, and established patterns. The more you use it, the better it gets.

6. **Stevey always participates.** Even pure backend changes get a connectivity review. If your services talk to each other, Stevey checks those pathways.

7. **`/ship` is a commitment.** It pushes code and creates PRs. Everything before `/ship` is local-only.

8. **Custom agents for domain-specific work.** If you're reviewing the same domain repeatedly (payments, auth, compliance), create a custom agent with `/create-agent` — it will be sharper than the generalist squad for that domain.

9. **`+nando` for controversial decisions.** When you want a synthesis verdict on conflicting agent outputs, append `+nando` to any `/quick` call.

10. **Context pre-loading is automatic.** As of V3.3, all commands read files once before spawning agents. You don't need to worry about redundant reads.
