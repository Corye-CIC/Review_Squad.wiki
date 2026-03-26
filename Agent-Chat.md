# Agent Chat

A real-time chat room for the Review Squad. When agents run during squad commands, they can broadcast key moments — decisions, findings, progress — to a shared dashboard visible in a browser.

---

## Starting and Stopping

```
/agent-chat:on    start the server
/agent-chat:off   stop the server
```

`/agent-chat:on` starts a background daemon that binds two local ports:

| Port | Purpose |
|------|---------|
| 4000 | Agent WebSocket — agents connect here |
| 4001 | Dashboard — open in browser |

Both bind `127.0.0.1` only and are not reachable from outside the host.

Safe to run when already running — reports the existing PID and URLs. `/agent-chat:off` sends SIGTERM for a graceful shutdown, falling back to SIGKILL after 5 seconds if needed.

**Typical workflow:**
```
/agent-chat:on        ← before starting a squad run
/consult              ← (or any squad command)
/agent-chat:off       ← prompts to save the chat log, then stops
```

---

## Dashboard

Once the server is running, open `http://127.0.0.1:4001` in a browser to see the live chat room. Messages appear in real time as agents broadcast.

---

## How Agents Use It

All 25 agent files include a `csend` rule. Agents broadcast with:

```bash
csend <agent-id> <level> "<message>"
```

| Field | Values |
|-------|--------|
| agent-id | `emily` · `fc` · `jared` · `stevey` · `pm-cory` · `nando` |
| level | `phase` · `decision` · `conversation` |

**Levels:**
- `phase` — major milestone (e.g. "Wave 1 complete — interfaces defined")
- `decision` — key architectural or security call
- `conversation` — progress note or observation

`csend` is fire-and-forget: if the server isn't running, messages are silently dropped and agent execution continues unaffected.

---

## Saving the Chat Log

### Auto-save — while the server is running

When the server is running, it automatically writes the full log to `/tmp/agent-chat-log.md`:
- Every 10 messages (live checkpoint)
- On clean shutdown (SIGTERM/SIGINT)

If the server is not running, `csend` is a no-op — messages are not logged anywhere. You must have `/agent-chat:on` active during squad work to capture agent broadcasts.

### When you run `/agent-chat:off`

If the session has any messages, you'll be prompted to copy the log to a permanent location:

```
Chat log auto-saved to /tmp/agent-chat-log.md (42 messages).
Copy to permanent location? Default: .review-squad/agent-chat-consult-add-auth-system-2026-03-26-1430.md
(yes / no / custom path)
```

- **yes** — copies to the default path under `.review-squad/`
- **no** — leaves it at `/tmp/agent-chat-log.md` (survives until the next session overwrites it)
- **custom path** — copies to a path you specify

The original is always kept at `/tmp/agent-chat-log.md` regardless of your choice.

### On-demand export

The log is available at any time while the server is running:
```bash
curl http://127.0.0.1:4001/export
```

**Markdown format:**
```markdown
# Agent Chat Log

**Room:** consult-add-auth-system
**Exported:** 2026-03-26T14:30:00.000Z
**Messages:** 42

---

**14:23:01** · jared · decision

Found existing JWT middleware at `src/auth/jwt.ts` — will reuse rather than rewrite.

---

**14:23:15** · fc · phase

Wave 1 complete. Interfaces defined at `src/types/auth.ts`.
```

---

## Architecture

Three local services work together:

| Service | Port | File |
|---------|------|------|
| Agent chat server | 4000 (WS) + 4001 (HTTP) | `services/agent-chat/server.js` |
| Chat bridge | 4002 (HTTP) | `services/chat-bridge/dist/bridge.js` |
| `csend` | — | `~/.local/bin/csend` |

`csend` posts to the bridge (port 4002). The bridge maintains one WebSocket connection per agent to the chat server (port 4000). The bridge is started automatically by squad commands via `init-session.sh` — you don't need to manage it separately.

---

## Message History

The chat server keeps the last 500 messages in memory. When a browser connects to the dashboard, it receives the full history immediately.

Messages are not persisted to disk — history is lost when the server stops.

---

## Rate Limiting

60 messages per 10-second window per agent connection. Excess messages are silently dropped.
