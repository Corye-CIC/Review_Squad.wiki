# Team Shared State

V5.0 Phase 3 ships `/squad-sync`, a five-subcommand command that synchronises the Review Squad knowledge base with a team-owned git remote. Multiple developers on the same project share a single growing `learnings.jsonl`, `patterns.md`, `codebase-map.md`, and `review-history.md`.

`agent-notes/` is per-user and is never synced.

---

## Setup

### Prerequisites

- A GitHub account with permission to create private repositories
- `GITHUB_TOKEN` exported in your shell (a PAT with `repo` scope)
- `jq` installed

### One-time init

```bash
/squad-sync --init https://github.com/your-org/squad-state-myproject
```

This does five things in order:
1. Verifies `.review-squad/` is in `.gitignore` — appends it if missing (blocking, not advisory)
2. Checks `GITHUB_TOKEN` is set
3. Validates the URL — rejects credential-embedded (`user:pass@`) and non-`https`/`git`/`git@` schemes
4. Creates a private `squad-state-<project>` repo on GitHub via API (10s timeout, single retry on 5xx)
5. Registers the `squad-state` remote in the local git repo

Then push your current state to the remote:

```bash
/squad-sync --push
```

---

## Daily use

### Push after a review session

```bash
/squad-sync --push
```

Copies `learnings.jsonl`, `patterns.md`, `codebase-map.md`, `review-history.md` to a temp clone of the remote, commits with a `chore(sync): push <project> state <date>` message, and pushes. Never touches `agent-notes/`.

### Pull before starting work

```bash
/squad-sync --pull
```

Clones the remote into a temp dir. For `learnings.jsonl`: union dedup — remote lines not already present locally are appended, no line is lost, `git merge` is never run on this file. For the other three files: remote-wins overwrite (local edits to these files are discarded — commit or back up first).

### Check sync status

```bash
/squad-sync --status
```

Output:
```
[squad-sync] Project:    myproject
[squad-sync] Remote URL: https://github.com/your-org/squad-state-myproject
[squad-sync] Last push:  2026-04-21T06:30:00Z
[squad-sync] Last pull:  2026-04-21T06:28:00Z
[squad-sync] Sync state: [synced]
```

Four possible sync states:
| State | Meaning |
|-------|---------|
| `[synced]` | Local tracking ref matches remote HEAD |
| `[remote has changes — run --pull]` | Remote is ahead |
| `[never synced — run --pull]` | Local tracking ref absent |
| `[remote unreachable]` | `git ls-remote` failed |

### Resolve conflicts after a pull

If a manual merge left conflict markers in a shared file:

```bash
/squad-sync --merge
```

Lists conflict markers with file names and line numbers, then prints step-by-step resolution instructions. After resolving: run `/squad-sync --push` to publish the clean version.

---

## What gets synced

| File | Sync strategy |
|------|--------------|
| `learnings.jsonl` | Union dedup — lines unique to remote are appended locally. No line is ever deleted. |
| `patterns.md` | Remote-wins overwrite |
| `codebase-map.md` | Remote-wins overwrite |
| `review-history.md` | Remote-wins overwrite |
| `agent-notes/` | **Never synced** — per-user local only |
| `config.json` | **Never synced** — local config only |

---

## Config schema

`/squad-sync --init` writes `.review-squad/<project>/config.json`:

```json
{
  "remote_url": "https://github.com/your-org/squad-state-myproject",
  "strategy": "git-v1",
  "sync_branch": "main",
  "team_members": []
}
```

Full schema reference: [`docs/squad-sync-config-schema.md`](https://github.com/Corye-CIC/Review_Squad/blob/main/docs/squad-sync-config-schema.md)

---

## Security

- `GITHUB_TOKEN` is env-only — never prompted, stored, logged, or embedded in URLs
- Credential-embedded URLs (`https://user:pass@...`) are rejected before any config write or git operation
- Scheme validation runs on `--init` and on every `--push`/`--pull` re-read from `config.json` (defence against tampered config)
- Temp dirs created with `chmod 700` and cleaned up via `trap ... EXIT`
- `--push` performs a fork safety check: `config.remote_url` must match `git remote get-url squad-state` before any clone

---

## Gotchas

1. **Never `git merge` learnings.jsonl** — union dedup only. Git merge on JSONL produces malformed JSON on any conflict.
2. **`--pull` overwrites local edits** to `patterns.md`, `codebase-map.md`, and `review-history.md` without confirmation. Commit or back up local changes before pulling.
3. **`--push` is required after `--init`** — `--init` creates and registers the remote repo but does not push state. Run `/squad-sync --push` immediately after.
4. **URL changes require confirmation** — if you re-run `--init` with a different URL, the command shows the old and new URL and requires `y` or `--yes` before proceeding.
5. **V1 dedup limitation** — full-line string match only. JSON entries with identical content but different field order are treated as distinct entries.
