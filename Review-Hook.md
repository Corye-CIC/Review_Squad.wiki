# Review Hook

`hooks/review-squad-gate.js` is a PostToolUse hook that monitors your coding session and suggests running `/review` at natural wrap-up points.

---

## Setup

Add to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/hooks/review-squad-gate.js"
          }
        ]
      }
    ]
  }
}
```

---

## When It Fires

**GSD mode** (detected by presence of `.planning/` directory):
- On phase completion commits

**Standard mode:**
- Git commit or `git add` with staged changes
- Test runner invocation (`npm test`, `pytest`, etc.)
- 5+ files edited followed by a build command

**Debounce:** 10-minute cooldown between advisories — it won't nag you every tool call.

---

## Advisory Message

When the hook fires:
```
REVIEW SQUAD ADVISORY: A commit is being prepared. N file(s) changed this session.
Consider running the Review Squad before committing.
```

The hook tracks whether a review was already run in the current session. Once Emily delivers her final verdict (CONFIRM or CHALLENGE), the hook suppresses further advisories for that session.

---

## PR Monitoring

The hook also detects outputs from the async CI watcher script (used by `/ship` for slow pipelines):

| File | What it means |
|------|--------------|
| `pr-success.md` | CI passed, PR ready to merge |
| `pr-failure.md` | CI failed — check details |
| `pr-timeout.md` | CI didn't complete within the watcher window |

These surface in the next session automatically.

---

## Staying Up to Date

The hook is updated by `/update` like any other squad file. If `hooks/review-squad-gate.js` changes in an update, you'll see:

```
NOTICE: hooks/review-squad-gate.js was updated. Verify the hook wiring in settings.json
still points to the correct path. Hook wiring is NOT auto-updated by /update.
Check: cat ~/.claude/settings.json | grep review-squad
```
