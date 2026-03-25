# Installation

## Prerequisites

- [Claude Code CLI](https://claude.com/claude-code) with Agent tool support
- Node.js 18+
- `gh` CLI (for `/ship` — PR creation and CI monitoring)
- `jq` (for the async CI watcher script used by `/ship`)

---

## Option A: Install via `/update-reviewsquad` (recommended)

Install the `/update-reviewsquad` command once:

```bash
curl -sf "https://raw.githubusercontent.com/Corye-CIC/Review_Squad/main/commands/update-reviewsquad.md" \
  -o ~/.claude/commands/update-reviewsquad.md
```

Then run `/update-reviewsquad` in Claude Code. It will sync all agents, commands, templates, and hooks from GitHub directly — no local clone required.

**First run:** downloads everything via the contents API.
**Subsequent runs:** uses the compare API to download only what changed since your last sync.

---

## Option B: Manual install from clone

```bash
git clone https://github.com/Corye-CIC/Review_Squad.git
cd Review_Squad

# Agents
cp agents/*.md ~/.claude/agents/

# Commands
cp commands/*.md ~/.claude/commands/

# HTML template (used by /ship)
mkdir -p ~/.claude/templates
cp templates/ship-presentation.html ~/.claude/templates/

# Hooks
cp hooks/review-squad-gate.js ~/.claude/hooks/
cp hooks/review-squad-context-monitor.js ~/.claude/hooks/
cp hooks/review-squad-statusline.js ~/.claude/hooks/
```

---

## Hook Setup

### PostToolUse hooks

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

### Statusline (required for context monitor)

The context monitor reads context data from a bridge file written by a `statusLine` hook. Add `review-squad-statusline.js` as your `statusLine`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "node ~/.claude/hooks/review-squad-statusline.js"
  }
}
```

This displays a context bar in your status line (`model | dir █████░░░░░ 50%`) and writes the bridge file the context monitor needs. If you already use `gsd-statusline.js`, keep it — it writes the same bridge file and no change is needed.

See [[Review Hooks]] for full details on all three hooks.

---

## Gitignore

Add `.review-squad/` to your project's `.gitignore` — PM Cory's persistent memory is local session state, not portable:

```
.review-squad/
```

---

## Staying Up to Date

Run `/update-reviewsquad` in Claude Code any time. It:

1. Fetches the latest SHA from the GitHub API
2. Compares against your local `~/.claude/review-squad-version`
3. Downloads only changed files
4. Never overwrites your custom agents (`~/.claude/agents/custom-*.md`)
5. Reports exactly what synced

```
Review Squad updated  (abc1234 → def5678)

Files synced (3):
  agents/jared-review.md
  commands/quick.md
  hooks/review-squad-gate.js
```

---

## Directory Layout (after install)

```
~/.claude/
  agents/
    emily-discuss.md
    emily-review.md
    father-christmas-review.md
    jared-review.md
    ... (25 agent files total)
    custom-*.md         ← your custom agents (never touched by /update-reviewsquad)
  commands/
    discuss.md
    research.md
    plan.md
    consult.md
    implement.md
    review.md
    ship.md
    audit.md
    quick.md
    create-agent.md
    update-reviewsquad.md
  templates/
    ship-presentation.html
  hooks/
    review-squad-gate.js
    review-squad-context-monitor.js
    review-squad-statusline.js
  review-squad-version   ← current installed SHA
```
