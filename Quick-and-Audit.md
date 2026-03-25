# `/quick` and `/audit`

---

## `/quick` — Ad-hoc Agent Dispatch

Run one or more agents directly on a short task. No lifecycle, no artifacts, no confirmation unless you ask for agents without modes.

### Three Execution Paths

| Path | How | When |
|------|-----|------|
| **Path 1** — Auto-route | No agents specified | Don't know who to ask; let domain heuristics decide |
| **Path 2** — Self-select pre-flight | Agents without modes | Want agents to suggest their own mode; confirm before work |
| **Path 3** — Explicit | Agents with `:mode` | Know exactly what you want; fires immediately |

---

### Syntax

```
# Path 1 — auto-routed
/quick <task description>

# Path 2 — self-select pre-flight
/quick <task description> fc,jared
/quick <task description> stevey,fc +nando

# Path 3 — explicit modes, fires immediately
/quick <task description> fc:implement
/quick <task description> fc:implement,jared:review
/quick <task description> jared:audit +nando

# Custom agents (always Path 3, no mode needed)
/quick <task description> custom-{name}
/quick <task description> custom-{name},jared:review
```

---

### Agent Aliases

| Alias | Full Name |
|-------|-----------|
| `fc` | father-christmas |
| `jared` | jared |
| `stevey` | stevey-boy-choi |
| `cory` | pm-cory |
| `nando` | nando |
| `emily` | emily (requires explicit mode) |

**Valid modes:** `implement`, `review`, `consult`, `audit`

**Emily modes:** `implement`, `review`, `discuss`, `research`, `plan`, `present`

---

### Path 1 — Auto-Route (no agents specified)

Domain heuristics pick the single best-fit agent and mode:

| Task keywords | Routes to |
|---------------|-----------|
| security / auth / validation / hardening | `jared` |
| database / schema / business logic / models | `father-christmas` |
| frontend / UX / accessibility / service connectivity | `stevey-boy-choi` |

Maximum two agents if the task genuinely spans two separable domains.

---

### Path 2 — Self-Select Pre-flight (agents without modes)

1. Each named agent runs a lightweight pre-flight in parallel using its consult mode
2. Each returns: `MODE`, `RELEVANCE` (high/medium/low), `REASON`
3. Only high-relevance agents proceed
4. You confirm the kept agents and their self-selected modes before work begins
5. If all agents return low relevance, you choose: `p` (proceed with highest-rated), `e` (edit list), `a` (abort)

---

### Path 3 — Explicit Modes (fires immediately)

Validates all agent names and modes, then spawns all agents in parallel. No pre-flight, no confirmation.

---

### `+nando` Flag

Appending `+nando` to any `/quick` call runs Nando as a synthesizer after the primary agents complete. Nando receives all agent outputs and produces a consolidated verdict.

```
/quick check this auth flow jared:review +nando
```

If `nando` is explicitly in the agent list with a mode AND `+nando` is present, the explicit mode takes precedence.

---

### Custom Agent Dispatch

Custom agents (created with `/create-agent`) are detected by a pre-check that runs before all other parsing:

- The pre-check validates the token matches `^custom-[a-zA-Z0-9_-]+$`
- Checks `~/.claude/agents/custom-{name}.md` exists
- If found: dispatches directly as Path 3 — no alias validation, no mode required
- `:mode` suffixes on custom agents are ignored with a visible note: `"Note: {name} is a single-mode agent — :{mode} suffix ignored."`
- Mixing custom agents with squad agents without explicit modes triggers: `"Mixed agent list: when using custom agents, all squad agents must have explicit modes."`

---

### Validation Errors

| Input | Error |
|-------|-------|
| No task description | `"Task description is required."` |
| Unknown alias (e.g. `carlos`) | `"Unknown agent: carlos. Valid aliases: fc, jared, stevey, cory, nando, emily."` |
| `emily` without mode | `"emily requires an explicit mode in /quick."` |
| Invalid mode (e.g. `fc:ship`) | `"Invalid mode 'ship' for fc. Valid modes: implement, review, consult, audit."` |
| More than 4 agents (Path 2) | `"Too many agents for /quick (max 4). Use /implement for full-squad work."` |
| Mixed (some with mode, some without) | `"Mixed agent list not supported: either all agents must have explicit modes or none."` |

---

### Output Format

```
=== FATHER CHRISTMAS (review) ===
{fc output}

=== JARED (review) ===
{jared output}

=== NANDO (synthesis) ===
{nando verdict}
```

No `.review-squad/` artifacts are written. No persistent memory updates.

---

## `/audit` — Deep Security, Architecture & Systems Audit

A deep-dive audit of the whole codebase or a specific subsystem. Heavier than `/review` — designed for security reviews, architecture assessments, or pre-launch hardening.

**Agents:** FC (systems/DB), Jared (security/arch) → Nando (synthesis)

```
/audit                    # full codebase
/audit src/auth/          # specific subsystem
```

**FC covers:** Database health, schema design quality, dead code, duplication, dependency hygiene, established patterns vs. deviations.

**Jared covers:** Auth flows, injection surfaces (SQL, XSS, command injection, path traversal), privilege escalation, system boundaries, coupling, secrets management, API surface.

**Nando synthesizes:** Consolidates both audits into a tiered report with prioritized remediation items.

**Use when:**
- Pre-launch security review
- Onboarding to an unfamiliar codebase
- After a major refactor to check for regressions
- Periodic architecture health check
