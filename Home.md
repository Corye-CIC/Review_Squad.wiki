# Review Squad — Documentation

A 6-agent review and development squad for [Claude Code](https://claude.com/claude-code). The squad covers the full development lifecycle from problem exploration through shipping, with specialized agents handling code quality, security, UX, program management, architectural oversight, and product management.

---

## Quick Start

**One-time install:**
```bash
curl -sf "https://raw.githubusercontent.com/Corye-CIC/Review_Squad/main/commands/update-reviewsquad.md" \
  -o ~/.claude/commands/update-reviewsquad.md
```
Then run `/update-reviewsquad` in Claude Code to sync everything.

**Most common entry points:**

| I want to... | Use |
|---|---|
| Review code I just wrote | `/review` |
| Auto-fix trivial review findings and re-review | `/review-auto` |
| Save session state before context exhaustion | `/handoff` |
| Run a phased refactor in parallel worktrees | `/fleet --spec <phased.md> --shards N` |
| Tune a theme with measurable fitness scoring | `/ui-iterate --theme <palette.ts>` |
| Check squad installation integrity | `/squad-health` |
| See squad usage metrics for the month | `/squad-metrics --period month` |
| Promote recurring blocker citations across projects | `/squad-learnings` |
| Check agent files against their canonical references | `/squad-drift` |
| Monthly executive summary with priorities | `/squad-report` |
| Review a huge diff without context collapse | `/review` (chunks automatically over 30 files) |
| Review each commit in a range separately | `/review HEAD~3..HEAD --incremental` |
| Run the squad on every PR automatically | Wire up `.github/workflows/review-squad.yml` — see [[CI Headless Squad]] |
| Quick question / one-off task | `/quick <task>` |
| Deep dive on a feature | `/consult` → `/implement` → `/review` |
| Build a project from scratch | `/discuss` → `/research` → `/plan` → `/consult` → `/implement` → `/review` → `/ship` |
| Create a project-specific agent | `/create-agent` |
| Watch agents chat in real time | `/agent-chat:on` then open `http://127.0.0.1:4001` |
| See squad verdict trends at a glance | `/dashboard` then open `http://127.0.0.1:4003` |
| Push a squad change I edited locally | `/sync-upstream` |
| Share squad learnings with my team | `/squad-sync --push` |
| Pull shared learnings from my team | `/squad-sync --pull` |
| Stay up to date | `/update-reviewsquad` |

---

## Navigation

| Page | What's in it |
|------|-------------|
| [[Installation]] | Prerequisites, setup steps, staying up to date |
| [[The Squad]] | All 6 agents — roles, modes, review scores, blocker rules |
| [[Lifecycle Commands]] | `/discuss` through `/ship` — what each phase does |
| [[Lifecycle Extensions]] | V4.2 commands: `/handoff`, `/review-auto`, `/fleet`, `/ui-iterate`, `/sync-upstream` |
| [[Quick and Audit]] | `/quick` syntax and dispatch modes, `/audit` |
| [[Custom Agents]] | `/create-agent` walkthrough — templates, tones, tools |
| [[Workflow Guide]] | When to use the full lifecycle vs. shortcuts, efficiency tips |
| [[Persistent Memory]] | PM Cory's cross-session memory system |
| [[Review Hooks]] | The PostToolUse hooks — review gate and context monitor |
| [[Project Rules]] | Opt-in per-project rules: commit hygiene + dev environment |
| [[Squad Patterns]] | Cross-project pattern library — Tier A domain + Tier B tooling (V4.3) |
| [[Observability]] | `/squad-metrics` and `/squad-health` — telemetry + integrity audit (V4.3) |
| [[Dashboard]] | `/dashboard` — read-only visual surface for verdict trends + stats at `127.0.0.1:4003` (V5.0 Phase 4) |
| [[Self Improving Squad]] | `/squad-learnings`, `/squad-drift`, `/squad-report` + false-positive tracking (V5.0) |
| [[Diff Classifier And Chunking]] | `/review` Step 0.5 classifier, Step 3.6 chunking, `--incremental` mode (V5.0) |
| [[CI Headless Squad]] | GitHub Actions workflow, bash wrapper, verdict JSON schema, `--ci` flags (V5.0 Phase 2) |
| [[Team Shared State]] | `/squad-sync` — sync shared squad state to a team git remote (V5.0 Phase 3) |
| [[Agent Chat]] | Real-time chat room — `/agent-chat:on/off`, dashboard, `csend` |

---

## The Squad at a Glance

| Agent | Role |
|-------|------|
| **Father Christmas (FC)** | Database admin, backend architect, code quality |
| **Jared** | Full-stack architect, security engineer |
| **Stevey Boy Choi** | UX/UI designer, frontend, microservices connectivity |
| **PM Cory** | Program manager, creative challenger, persistent memory |
| **Nando** | Lead architect, squad director, final technical verdict |
| **Emily** | Product manager, validation test designer, final reviewer |

---

## The Lifecycle

```
/discuss → /research → /plan → /consult → /implement → /review → /ship
```

You can enter at any point. Use `/quick` for tasks that don't need the full lifecycle.

---

## Versions

| Version | What shipped |
|---------|-------------|
| **V5.0 Phase 3** | `/squad-sync` — team shared state. Five subcommands sync `learnings.jsonl`, `patterns.md`, `codebase-map.md`, `review-history.md` to a team-owned git remote. Union dedup on `learnings.jsonl` (never `git merge`). Remote-wins overwrite for the rest. `agent-notes/` is per-user and never synced. SSRF-safe config re-reads, credential-embedded URL rejection, fork push safety, `chmod 700` temp dirs, `.last-push`/`.last-pull` sentinels for honest status. `docs/squad-sync-config-schema.md` documents config schema and migration path. |
| **V5.0 Phase 2** | CI + headless squad — see [[CI Headless Squad]] |
| **V5.0 Phase 1** | Self-improving squad + diff classifier — see [[Self Improving Squad]] and [[Diff Classifier And Chunking]] |
| **V4.1.4** | `/debate` voice discipline + 3-round structure. Class 1: banned `"[Name] didn't just [verb]"` opener; rebuttals must engage a named peer before Nando. Class 2: voice profiles converted to hard RULES — Emily (`"Look"`, ≤6-word sentence, end on human/dollar, dash self-interrupt), FC (25-word cap, landing closer), Jared (`"The problem is"`, sardonic aside, cold open), PM Cory (`"Sure, X — but"`, `"Here's the thing"`, dash self-interrupt), Nando (first-name call-outs, every assessed agent named). Class 3: Round 3 added (falsifiable claims); steelman required in openings; judging criteria in announce. |
| **V4.1.3** | `/debate` orchestrator overhaul: 2-round structure (opening statements → Nando interim verdict → rebuttals → final verdict). Nando names the Round 1 leader and calls out weak arguments, then is free to reverse on strong rebuttals (`VERDICT CHANGED:` / `VERDICT STANDS:`). Six reliability fixes: `spawnSync` replaces `execSync`, parallel connections via `Promise.all`, 10-second connect timeout, `ws.once` ack handler, `0o600` config file permissions, 900ms→100ms post delay. Dashboard cleared at debate start via `POST /clear` — browser refresh always shows a clean room. |
| **V4.1.2** | Emily + PM Cory review intelligence enhancements. Emily: Pre-Implementation Gate for auth/security/PII reviews; Requirements Coverage split into Defined Criteria vs Undefined Criteria; CHALLENGE items require `Grounded in:` citations; Open Questions section for ungroundable concerns. PM Cory: Coverage Check requires per-agent file lists from reviewer citations; Question Pre-Check gate with auditable dropped-questions log; BLOCK / REQUIRED / RECOMMENDED severity tiers on Questions for Nando; Verdict Recommendation template. Both agents passed full Review Squad self-review (REVISE verdict applied and cleared). |
| **V4.1.1** | Eight precision fixes to Nando from Review Squad REVISE verdict on V4.1: Protocol 1 grounding adapted to consult context; implement-mode Fail check 3 routes to Path 3 deviation protocol; canonical preamble made mode-neutral; `<!-- adapted from -->` comments; "Commit atomically" removed from consult mode; fractional step numbers renumbered; docs/nando.md consult process updated with Scope Gate and Finding Validity Pre-Check. |
| **V4.1** | Nando Architect Intelligence Layer: Finding Validity Pre-Check, Cross-Agent Convergence Check, Verdict Integrity Check. |
| **V4.0** | **Craft Intelligence** added to Father Christmas (all four modes): 8-smell code smell taxonomy, naming precision rules, structure standards with hard limits, quality enforcement tiers (REJECT/WARN/NOTE), SOLID deep cuts, design pattern use/don't-use guidance, elegance heuristics. Database Authority extended with query pattern rules, index intelligence, migration safety, and integrity patterns. Three-part finding reporting standard enforced. Seven precision fixes: cyclomatic complexity formula corrected, idempotency pre-check added to Integrity Patterns, quality gates template structured as REJECT/WARN/NOTE, FK REJECT rule scoped, finding reporting standard mode-qualified for consult, role block drive ordering corrected, thoughtfulness check expanded to full 8-smell taxonomy. |
| **V3.9** | **Design Voice** added to Stevey (all three modes): greenfield/adaptive mode detection, four aesthetic frameworks, design vocabulary with shelf-life signals, craft depth across typography/color/motion/spatial composition, anti-pattern registry. **Security Intelligence** added to Jared (all three modes): 12 Tier 1 OWASP Core vectors + 11 Tier 2 advanced vectors, each with exploit path + code signature + hardened fix. Three-part finding standard enforced. Security review checklist restructured to Tier 1 (8 mandatory) + Tier 2 (10 conditional). Both layers backed by canonical reference files in `agents/_shared/`. |
| **V3.8** | `/debate-false-positive` command — structured 3-round multi-agent debate for false positive stress testing. Pre-flight gate system: mandatory verification checks injected into agent prompts before any finding can be raised. 11-run calibration: 7/7 false positives cleared with 0 phantom claims (up from 1/6 cleared at baseline). Emily's phantom scoring definition narrowed to objectively false claims. |
| **V3.7** | Agent quality pass from debate session analysis. Emily: deduplication guard, pre-defined problem fast-track. FC review: cross-agent connections output section. Jared review: proportional threat calibration, cross-reference pass. Stevey review: chain-citing requirement, invisible-bugs ownership, user-visible impact priority. Nando: Emily added to roster, logical fallacy identification, Emily CHALLENGE resolution protocol. PM Cory: receipts-backed challenges, outcome specificity. Cross-cutting: stale copy-paste rules removed, parallel execution contradiction resolved, PM Cory memory carve-out fixed. |
| **V3.6** | Context monitor hook (`review-squad-context-monitor.js`) — WARNING at 65% context used, CRITICAL at 75%. GSD workflow integration removed — standalone tool, no external dependencies. `/audit` persists findings to `.review-squad/learnings.jsonl` and `review-history.md`. Agent chat enabled — all 25 agents can `csend` to a live dashboard; `/agent-chat:on` and `/agent-chat:off` to control the server. |
| **V3.5** | `/create-agent` — interactive custom agent builder. 6 templates, 5-question Q&A, preview before write. Custom agents dispatched via `/quick`, protected from `/update-reviewsquad`. |
| **V3.4** | `/update-reviewsquad` rewritten to use curl — no local clone required. SHA-validated, incremental diffs, version tracking. |
| **V3.3** | Context Pre-Loading Protocol — orchestrator reads all files once, injects into every agent. 6N file reads → 1 per review cycle. |
