# Dashboard

V5.0 Phase 4 adds a read-only visual surface for squad telemetry: a standalone Node.js HTTP server at `127.0.0.1:4003` that reads `squad-metrics.jsonl` across every project on your machine and renders a three-column single-page dashboard.

It complements [[Observability]]'s `/squad-metrics` CLI. Same data, different surface: the CLI is best for point-in-time queries and scripting, the dashboard is best for at-a-glance trend reads ("has my REVISE rate dropped in the last 30 days?") without running any command.

---

## Starting the dashboard

```
/dashboard
```

Starts `services/dashboard/server.js` as a nohup daemon with a PID file at `/tmp/dashboard.pid` and a log at `/tmp/dashboard.log`. Polls `http://127.0.0.1:4003/` up to 5 seconds for readiness, then prints the URL.

To stop:
```bash
kill $(cat /tmp/dashboard.pid)
```

Only one instance can run at a time. If port 4003 is already bound, the server exits 1 with a `lsof -i :4003` hint.

---

## What you see

```
┌─────────────┬──────────────────────────────────────┬───────────────┐
│ Projects    │ Cross-project verdict trend          │ Agent chat    │
│             │ [stacked bar chart — last 8 weeks]   │               │
│  proj-a     │                                      │  [live feed   │
│  proj-b *   │ Summary stats                        │   from port   │
│  proj-c     │ APPROVE / REVISE / BLOCK / auto-fix  │   4001]       │
│             │                                      │               │
│             │ Drift — placeholder (Phase 4C)       │               │
└─────────────┴──────────────────────────────────────┴───────────────┘
```

### Left column — Projects

- One row per deduplicated project (worktrees grouped under the root name — see [Worktree dedup](#worktree-dedup) below).
- Badges show the APPROVE / REVISE / BLOCK counts per project, all-time.
- Click a row (or Tab + Enter) to scope the Summary panel to that project. The cross-project trend chart always shows all projects regardless of filter; the scope note under the chart title makes this explicit.
- There is also a `<select>` project filter above the list for keyboard-first users.

### Center column — Metrics

- **Verdict trend** — stacked SVG bar chart of the last 8 ISO weeks. Each bar is `APPROVE` (green hatch) + `REVISE` (yellow vertical lines) + `BLOCK` (red dots). Pattern fills carry meaning without relying on color — critical for color-blind users and high-contrast modes.
- **Window toggle** — `7d` / `30d` / `All`. Filters the weeks included in the chart and the stats strip. Filter is client-side on already-loaded data (no server round trip).
- **Summary stats** — four cards: APPROVE / REVISE / BLOCK counts in the active window, plus total auto-fix rounds (not windowed — cumulative signal).
- **Drift panel** — placeholder. Phase 4C will wire `/squad-drift --cache` output into this panel so drift state is visible without running the command.

### Right column — Agent chat

Live WebSocket feed from the agent-chat server at port 4001. Same data you see with `/agent-chat:on` + browser, just embedded in the dashboard. If 4001 isn't running the panel shows "Disconnected — retrying in Ns" with exponential backoff (1s → 30s cap, ±500ms jitter).

Protocol is derived from `location.protocol` so it works behind HTTPS termination (`wss:` on HTTPS, `ws:` otherwise).

---

## Data sources

| Source | What it provides |
|---|---|
| `~/.claude/projects/*/memory/squad-metrics.jsonl` | Per-project verdict / auto-fix / command events written by the [[Review Hooks]] telemetry hook |
| Port 4001 (agent-chat) | Live chat panel — optional, panel gracefully shows disconnected when 4001 is down |
| `.review-squad/<project>/` | Reserved for Phase 4C team-aggregation view — not read in Phase 4 |

The server does not write anything and does not mutate any file it reads. It accepts only `GET` (responds 405 with `Allow: GET` on other methods).

### Worktree dedup

Multiple worktrees of the same project produce separate JSONL files (one per sanitized cwd). The dashboard strips `(--worktrees-.+|-.worktrees-.+)$` from the directory name and groups under the root:

| Raw directory name | Deduped project |
|---|---|
| `Review_Squad` | `Review_Squad` |
| `Review_Squad-.worktrees-feature-x` | `Review_Squad` |
| `my-app-.worktrees-main` | `my-app` |
| `my-app--worktrees-main` | `my-app` |

Both worktree patterns are matched — the leading `-.` form comes from path sanitization of `/.worktrees/`, the `--` form from projects whose name already contains a hyphen before `worktrees`.

---

## Schema contract

Every JSONL record carries `schema_version: "1"`. `docs/squad-metrics-telemetry-schema.md` documents the full v1 shape for all 7 event types (`verdict`, `auto-fix-round`, `auto-fix-applied`, `command-invoked`, `command-completed`, `fleet-shard-complete`, `finding-overturned`) plus additive-vs-breaking change rules.

Reader rules:
- Records without `schema_version` are treated as implicit v1 (backfill compatibility with pre-V5.0 records).
- Records with an unrecognized `schema_version` are skipped and counted in a `parse_warnings` field returned by `/api/metrics`. The header shows a yellow pill "N parse warnings" when the counter is non-zero.

When a future version lands, this contract means today's consumers (dashboard + future CI tooling) don't break — they skip what they don't recognize and log the skip count.

---

## Security model

Local-only tool. Hardened for the threat model of "another process on this machine" rather than "remote attacker."

- **Loopback bind** — `127.0.0.1:4003` only. No `0.0.0.0`.
- **DNS rebinding guard** — Host header must be `127.0.0.1:4003` or `localhost:4003`. Anything else returns 400.
- **Symlink rejection** — JSONL paths are resolved via `fs.promises.realpath` and checked against `metricsRoot + path.sep`. A symlink pointing outside the expected base is dropped silently.
- **Size cap** — files over 5 MB are skipped and counted in `parse_warnings`.
- **Prototype pollution guard** — all parsed JSONL key lookups use `Object.prototype.hasOwnProperty.call(target, key)`.
- **No `cwd` leak** — the API response never includes the `cwd` field from telemetry records. `cwd` is used internally to resolve file paths and is stripped from everything sent to the browser.
- **Response hardening** — all responses set `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, and HTML routes additionally set `X-Frame-Options: DENY`.

There is no auth. Running this on a shared machine exposes squad usage to anyone with shell access to that machine — same trust model as reading `~/.claude/` directly.

---

## Accessibility

WCAG 2.1 AA. Spot-checked with axe and manual assistive-tech walks:

- SVG chart has `role="img"` + `aria-labelledby="trend-title trend-desc"` + `focusable="false"`. `<title>` and `<desc>` children survive every `renderTrend()` call (the clear-and-rebuild preserves them alongside `<defs>`).
- Pattern fills differentiate verdicts without color. Color-blind users see the same distinctions; high-contrast mode users do too.
- `<section aria-labelledby="trend-heading">` with a visually-hidden `<h2>` gives the metrics column an accessible heading for screen-reader navigation.
- Selected project uses `aria-current="true"` (not orphaned `aria-selected` — that attribute is only valid in listbox/grid/tab roles).
- `:focus-visible` outlines are always explicit 2px accent-blue rings. Never `outline: none` on focusable elements.
- `--text-muted` contrast is 5.1:1 on the dark background (token value `#768390` over `#0d1117`), above the 4.5:1 AA threshold for 11-12px labels.
- Paired visually-hidden data table mirrors the SVG chart for screen readers — same numbers, no SVG parsing required.
- `prefers-reduced-motion: reduce` disables bar entry animation and the WebSocket-connecting pulse. `prefers-contrast: more` hardens borders to system ButtonText.

---

## Tests

Two suites, both green on every commit:

- **Unit** (`npx tsx --test services/dashboard/__tests__/server.test.ts`) — 9 tests. Route status codes, `schema_version` gating, implicit-v1 handling, unknown-version parse-warning counter, worktree dedup, method gate (`POST` → 405 with `Allow` header), team endpoint stub, `EADDRINUSE` surfaces via the `onError` callback.
- **E2E** (`npx playwright test tests/e2e/dashboard.spec.ts`) — 7 tests. Page title, API `schema_version`, accessibility landmarks, drift panel `aria-live`, SVG `role`/`aria-labelledby`/`title`/`desc` attached-after-render, project scope-note visibility, error banner on 500.

The Playwright config bootstraps the server via `webServer` so E2E runs work on a clean checkout.

---

## Troubleshooting

### "Port 4003 in use" on start

```bash
lsof -i :4003
# kill the existing process, or:
kill $(cat /tmp/dashboard.pid)
```

### "No data for this window"

Empty state. Either you've never run the squad with the telemetry hook installed, or the current window has no verdicts. Switch to `All` and see if anything shows. If still empty, check that the hook is wired:

```
/squad-health
```

If `squad-telemetry.js not referenced in PostToolUse` shows in the output, wire it manually — see [[Review Hooks]].

### Chat panel stuck "Disconnected"

Port 4001 (agent-chat) isn't running. Start it:

```
/agent-chat:on
```

The dashboard will reconnect on the next backoff tick.

### Dashboard renders but the chart is blank

Open DevTools console. If you see SVG-related errors, the `<title>`/`<desc>` preservation in `renderTrend()` has regressed. Verify `services/dashboard/public/index.html` preserves `title`, `desc`, and `defs` when clearing SVG children before rebuilding bars.

### Parse warnings pill is yellow

One or more JSONL records could not be parsed or have an unrecognized schema version. The counter is informational — records are skipped, not fatal. If the count grows, investigate:

```bash
grep -v '^{' ~/.claude/projects/*/memory/squad-metrics.jsonl | head
```

---

## Dashboard vs `/squad-metrics`

| Use case | Tool |
|---|---|
| "What's my verdict trend over the last month?" | Dashboard |
| "Give me an exact count of REVISEs in week 2026-W14" | `/squad-metrics --period week` |
| "I want to glance at squad health on a second monitor" | Dashboard |
| "Pipe usage data into a script" | `/squad-metrics --json` |
| "Which reviewer gets overturned most?" | `/squad-report` |
| "Did Phase 3 shared state get picked up by my team?" | Dashboard (Phase 4C team panel) / `/squad-sync --status` |

Both surfaces read the same JSONL files. Neither writes. Running both simultaneously is safe and expected.

---

## Phase 4 scope boundary

**Shipped:**
- Read-only server + three-column UI
- Verdict trend + summary stats + project list
- Full WCAG 2.1 AA compliance
- Zero npm runtime deps
- 16 tests (9 unit + 7 E2E)

**Deferred to Phase 4C:**
- Functional drift panel (requires `/squad-drift --cache` output writer)
- Team-level aggregation view (reuses Phase 3 `/squad-sync` state after the shared-state format stabilizes)
- False-positive leaderboard (reactivates when `finding-overturned` events cross 3 per class)
- 90-day window toggle (reactivates when any project crosses 100 verdict events)

**Explicitly out of scope:**
- Auth of any kind
- Mobile / responsive below 1024px
- Write endpoints
- CSV/export
- Backfilling `schema_version` onto legacy records (implicit-v1 reader rule handles them)
