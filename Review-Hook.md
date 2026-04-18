# Review Hooks

Three PostToolUse hooks and one statusLine hook ship with the Review Squad (V4.3+). Install all four for the full experience.

---

## Setup

Add the PostToolUse hooks and the statusLine to `~/.claude/settings.json`:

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
  },
  "statusLine": {
    "type": "command",
    "command": "node ~/.claude/hooks/review-squad-statusline.js"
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

### When It Stays Silent (V4.2)

The hook suppresses the advisory in three cases to keep signal high on real work:

1. **Review_Squad meta-work.** If the current working directory is the Review_Squad repo itself (detected via `git remote get-url origin` matching `/Review_Squad(\.git)?$`), the hook exits silently. The squad reviewing its own changes produces no useful verdict.
2. **Personal Claude config edits.** If every file edited this session is under `~/.claude/` (commands, agents, hooks, project-rules), the hook exits silently. These are harness config, not project code.
3. **Pure docs diffs.** If every file edited this session is a README, CHANGELOG, `/docs/` entry, or `*.txt` file, the hook exits silently. Markdown files inside code paths (`/commands/`, `/agents/`, `/skills/`, `/hooks/`, `/templates/`, `/project-rules/`, `/src/`, `/scripts/`) still count as code and will trigger the advisory — those are functional prompts, not docs.

All three skips fail-open: if detection errors (e.g., `git` not available), the hook continues with its normal behavior rather than suppressing incorrectly.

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

## Statusline Hook (`review-squad-statusline.js`)

Displays a live context bar in the Claude Code status line and writes the bridge file that the context monitor reads. Required for context warnings to fire.

### Output

```
claude-sonnet-4-6 | my-project ████████░░ 78%
```

The bar uses 10 segments: green below 65% used, yellow 65–75%, red above 75%.

### Bridge file

On every render it writes `/tmp/claude-ctx-{session_id}.json`:

```json
{ "session_id": "...", "remaining_percentage": 22.4, "used_pct": 77.6, "timestamp": 1234567890 }
```

The context monitor reads this file on each tool use to determine whether to emit an advisory.

### If you already use `gsd-statusline.js`

`gsd-statusline.js` writes the same bridge file. If it's already configured as your `statusLine`, no change is needed — the context monitor will work automatically.

Only one `statusLine` can be active at a time, so don't configure both.

---

## Telemetry Hook (`squad-telemetry.js`) — V4.3+

**Purpose:** Records squad events to `~/.claude/projects/<sanitized-cwd>/memory/squad-metrics.jsonl` so `/squad-metrics` can summarize usage over time.

**What gets captured:**
- `verdict` — APPROVE / REVISE / BLOCK from Nando, CONFIRM / CHALLENGE from Emily (detected in Agent output)
- `auto-fix-applied` — per-worker SUCCESS or abort (MULTI-FILE / NOT FOUND / UNEXPECTED) from `/review-auto` dispatches
- `auto-fix-round` — detected via `chore(auto-fix): round N` commit messages
- `fleet-shard-complete` — detected via `git worktree remove fleet-wt<N>` commands
- `command-invoked` — for `/handoff` (`.claude/handoff.md` writes) and `/ui-iterate` (ui-iterations report writes)

**Event schema** (one JSON per line):
```json
{
  "ts": "2026-04-18T10:12:33Z",
  "session_id": "...",
  "project": "GSD-CIC",
  "cwd": "/home/corye/Claude/GSD-CIC",
  "event": "verdict",
  "command": "/review",
  "detail": { "reviewer": "nando", "verdict": "APPROVE" }
}
```

**Wiring:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node \"/home/corye/.claude/hooks/squad-telemetry.js\""
          }
        ]
      }
    ]
  }
}
```

No matcher — the hook detects squad events internally. Fail-open on any I/O error. Never blocks tool use.

---

## Staying Up to Date

All four hooks are synced by `/update-reviewsquad` like any other squad file. If either hook changes in an update, you'll see:

```
NOTICE: hooks/review-squad-gate.js was updated. Verify the hook wiring in settings.json
still points to the correct path. Hook wiring is NOT auto-updated by /update-reviewsquad.
Check: cat ~/.claude/settings.json | grep review-squad
```
