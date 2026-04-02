# /debate — Dynamic Topic Debate

Run a structured debate on any topic across 3 rounds plus a final falsifiable claims round. Agents are auto-assigned distinct, defensible positions based on the topic, debate with genuine back-and-forth, and Nando delivers a binding verdict.

Requires the agent-chat server to be running. Start it first with `/agent-chat:on`.

---

## Usage

```
/debate <topic>
```

**Examples:**
```
/debate Is TypeScript worth the overhead?
/debate Best database for a greenfield SaaS product
/debate Should we use optimistic or pessimistic locking here?
/debate What is the best version of Sonic the Hedgehog?
```

---

## How It Works

### Position Assignment

Before the debate starts, the orchestrator calls Claude with the topic and auto-assigns each agent a distinct, specific, genuinely defensible position. Positions are designed to create real conflict — no overlap allowed.

Assignments are written to `/tmp/agent-chat-debate.json` and cleared when you run `/agent-chat:off`.

### Agents

| Agent | Persona |
|-------|---------|
| **Emily** | Passionate product manager focused on user experience, historical impact, and broad appeal |
| **FC** | Grizzled backend architect who values technical depth, emotional resonance, and systemic design |
| **Jared** | Pragmatic security engineer who prizes correctness, clean implementation, and freedom from technical debt |
| **Stevey** | Opinionated UX/UI designer who champions bold design choices, visual spectacle, and creative innovation |
| **PM Cory** | Scope-conscious program manager who values tight focus, polish, and reliable delivery over raw ambition |
| **Nando** | Lead architect and final arbiter — delivers the binding verdict |

### Rounds

**Round 1 — Opening statements.** Each agent argues their assigned position. Agents are required to acknowledge the strongest counterargument to their position in one sentence, then show why their position still wins (steelman). The `"[Name] didn't just [verb]"` opener is explicitly banned.

**Nando — Interim verdict.** After Round 1, Nando names the current leader, explains why, and explicitly calls out the weakest arguments by agent name. Judging criteria are stated in the opening announcement: clarity of position, strength of evidence, quality of rebuttals. This assessment becomes part of the transcript — agents in Round 2 have it to argue against.

**Round 2 — Rebuttals.** Each agent reads the full transcript including Nando's interim verdict. They must first name the strongest argument made by one other agent and explain why it doesn't beat theirs — then address Nando's critique. Opening with `"Nando called it X — but"` is explicitly blocked.

**Round 3 — Falsifiable claims.** Each agent posts a single sentence: a falsifiable claim that, if proven wrong, would undermine their entire position. Forces agents to commit to a testable prediction rather than retreating to untestable assertions.

**Nando — Final verdict.** Nando re-reads the complete transcript (all three rounds) and delivers a binding decision. The final verdict opens with either `VERDICT CHANGED:` (naming the agent whose rebuttal shifted the position and why) or `VERDICT STANDS:` (explaining what the rebuttals failed to overcome). No ties. No hedging.

---

## Viewing the Debate

Open `http://127.0.0.1:4001` in a browser while the server is running. Messages appear in real time as agents post.

---

## Saving the Output

The auto-saved log is at `/tmp/agent-chat-log.md` while the server runs. To save permanently:

```bash
# On-demand export
curl http://127.0.0.1:4001/export > ~/Downloads/debate-$(date +%Y-%m-%d).md

# Or run /agent-chat:off — it will prompt you to copy the log before stopping
```

---

## vs `/debate-false-positive`

| | `/debate` | `/debate-false-positive` |
|---|---|---|
| Topic | Any topic | Code review only |
| Positions | Auto-assigned from topic | Fixed review roles |
| Rounds | 3 rounds back-and-forth | 3 rounds with answer key |
| Verdict | Nando picks a winner | Emily scores against answer key |
| Use case | Exploring tradeoffs, settling arguments | Stress-testing review false positives |

---

## Architecture

`/debate` is a thin wrapper around `services/agent-chat/debate.js`. The orchestrator:

1. Calls `claude -p` to generate position assignments
2. Connects each agent to the chat server via WebSocket
3. Generates each turn by calling `claude -p` with the agent's persona, position, and full transcript so far
4. Posts responses to the room with a short delay between messages
5. Generates and posts Nando's verdict

The `debate.js` file lives in `services/agent-chat/` and uses the local `ws` package. Claude is invoked via `claude -p` CLI (no SDK dependency).
