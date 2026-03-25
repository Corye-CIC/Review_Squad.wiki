# Custom Agents

Build your own agents tailored to your project's domain using `/create-agent`. Custom agents live at `~/.claude/agents/custom-{name}.md`, are never overwritten by `/update-reviewsquad`, and dispatch via `/quick` like any squad agent.

---

## Creating an Agent

Run `/create-agent` — no arguments needed. The command walks through 5 questions.

### Q1: Template

| Option | Template | Default Tools |
|--------|----------|---------------|
| A | Security reviewer | Read, Grep, Glob |
| B | Code quality reviewer | Read, Grep, Glob |
| C | Domain expert | Read, Grep, Glob, Bash |
| D | Documentation reviewer | Read, Grep, Glob |
| E | Performance reviewer | Read, Grep, Glob, Bash |
| F | Blank (define everything) | Read, Grep, Glob |

### Q2: Name

Becomes the filename (`custom-{name}.md`) and the dispatch token. Rules:
- Lowercase letters, digits, hyphens only (`a-z`, `0-9`, `-`)
- No uppercase, spaces, or special characters
- Cannot start or end with a hyphen
- If the name already exists, an overwrite warning fires immediately before continuing

### Q3: Specialization

For all templates except **blank**: one or two sentences describing what the agent focuses on (e.g. `"OAuth flows and JWT validation"`, `"payments processing and PCI DSS compliance"`).

For **blank**: free-form description of the agent's role — this defines everything.

For `domain-expert` and `blank`, the focus areas are generated from your description. For all other templates, the pre-defined focus areas are used and refined to reflect your specialization.

### Q4: Tone

| Option | Tone | Personality |
|--------|------|-------------|
| A | Direct and blunt | Verdicts not suggestions. No hedging. |
| B | Collaborative and warm | Senior colleague, not a judge. Explains reasoning. |
| C | Formal and precise | Technical terminology. Severity categories. |
| D | Neutral | Observations only. No editorialising. |

### Q5: Tools

Defaults come from the template. Valid tools: `Read`, `Write`, `Edit`, `Bash`, `Grep`, `Glob`.

> `Agent` and `AskUserQuestion` are not available for custom agents.

Say "looks good" to accept defaults, or specify additions/removals.

---

## Preview Before Write

After Q5, a full preview is shown:

```
─────────────────────────────────────────
Agent: custom-payments-expert
File:  ~/.claude/agents/custom-payments-expert.md
─────────────────────────────────────────
---
name: custom-payments-expert
description: Domain expert in payments processing and PCI DSS compliance
tools: Read, Grep, Glob, Bash
---

<role>
You are payments-expert — a domain expert in payments processing and PCI DSS compliance.

Direct and no-nonsense. You don't sugarcoat...
</role>
...
─────────────────────────────────────────

Type "yes" to write the file, or tell me what to change.
```

You can request changes — the preview regenerates. Structural constraints are re-enforced on every regeneration (`name:` must stay `custom-{NAME}`, all three blocks must be present).

---

## Dispatching Custom Agents

```bash
/quick <task> custom-{name}
/quick <task> custom-{name},jared:review    # mixed list — squad agents need :mode
/quick <task> custom-{name} +nando          # with Nando synthesis
```

Custom agents always run as Path 3 (direct dispatch, no pre-flight). The `:mode` suffix is silently ignored with a note.

---

## Agent File Format

```markdown
---
name: custom-{NAME}
description: {one-line, max 120 chars}
tools: Read, Grep, Glob, Bash
---

<role>
You are {NAME} — {role description}.

{personality paragraph}
</role>

<focus>
- {focus area 1}
- {focus area 2}
- {focus area 3}
</focus>

<rules>
- Only review files within your specialization
- Be specific: point to exact file and line number
- {communication rule from tone}
</rules>
```

---

## Protection from `/update-reviewsquad`

`/update-reviewsquad` never overwrites files whose basename starts with `custom-`. Your agents are safe through every update.

---

## Example Agents

**Security specialist:**
```
/create-agent → A (security) → hipaa-reviewer → "PHI handling and HIPAA compliance" → C (formal) → looks good
```

**Domain expert:**
```
/create-agent → C (domain) → payments-expert → "payments processing and PCI DSS" → A (direct) → looks good
```

**Project-specific quality reviewer:**
```
/create-agent → B (quality) → react-query-reviewer → "React Query patterns and cache invalidation" → B (collaborative) → looks good
```
