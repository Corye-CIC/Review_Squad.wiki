# Review Hooks

Two PostToolUse hooks ship with the Review Squad. Install both for the full experience.

---

## Setup

Add both hooks to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/hooks/review-squad-context-monitor.js"
          }
        ]
      },
      {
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

## Review Gate Hook (`review-squad-gate.js`)

Monitors your coding session and suggests running `/review` at natural wrap-up points.

### When It Fires

- Git commit or `git add` with staged changes
- Test runner invocation (`npm test`, `pytest`, etc.)
- 5+ files edited followed by a build command

**Debounce:** 10-minute cooldown between advisories — it won't nag you every tool call.

### Advisory Message

When the hook fires:
```
REVIEW SQUAD ADVISORY: A commit is being prepared. N file(s) changed this session.
Consider running the Review Squad before committing.
```

The hook tracks whether a review was already run in the current session. Once Emily delivers her final verdict (CONFIRM or CHALLENGE), the hook suppresses further advisories for that session.

### PR Monitoring

The hook also detects outputs from the async CI watcher script (used by `/ship` for slow pipelines):

| File | What it means |
|------|--------------|
| `pr-success.md` | CI passed, PR ready to merge |
| `pr-failure.md` | CI failed — check details |
| `pr-timeout.md` | CI didn't complete within the watcher window |

These surface in the next session automatically.

---

## Context Monitor Hook (`review-squad-context-monitor.js`)

Warns when the context window approaches limits so you know when to `/compact` before auto-compaction causes data loss.

### Thresholds

| Level | Context used | Remaining | Action |
|-------|-------------|-----------|--------|
| **WARNING** | 65% | 35% | Consider running `/compact Focus on [active feature]` soon |
| **CRITICAL** | 75% | 25% | Run `/compact` immediately — auto-compaction is imminent |

**Debounce:** fires at most once per 5 tool uses per threshold per session.

### Advisory Messages

**WARNING:**
```
Context window WARNING: 65% used, 35% remaining.
Consider running /compact Focus on [active feature] soon to preserve context quality.
```

**CRITICAL:**
```
Context window CRITICAL: 75% used, 25% remaining.
Run /compact Focus on [active feature] now to avoid auto-compaction data loss.
Before compacting, save any critical values (stack traces, config, function names) to a file.
```

---

## Staying Up to Date

Both hooks are synced by `/update-reviewsquad` like any other squad file. If either hook changes in an update, you'll see:

```
NOTICE: hooks/review-squad-gate.js was updated. Verify the hook wiring in settings.json
still points to the correct path. Hook wiring is NOT auto-updated by /update-reviewsquad.
Check: cat ~/.claude/settings.json | grep review-squad
```
