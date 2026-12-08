---
name: agent-history-search
description: >-
  搜索本机所有 AI 宿主的历史聊天记录，或定位某个提交/改动出自哪个窗口。用户说「搜聊天历史」「查下历史」「看下历史记录」「根据我历史的话」「我记得之前…」「我之前说过什么」「以前交代过」「找旧对话」「之前那个窗口」「另外一个窗口」「别的窗口」「哪个窗口做的/提交的」时使用。不用于查微信聊天记录或只看 git commit 历史。
---

# agent-history-search

Search entry point over `recall-fast` (zero-resident-RAM Rust Tantivy engine indexing pure Q&A text across historical backup shards and live `<7d` agent logs; falls back to legacy `recall` only if `recall-fast` is unavailable). Covers Claude Code, Codex, Cursor CLI, pi, Droid, Grok, Kimi, Oh My Pi, DSH, mimocode, OpenCode, Devin, Antigravity (including Orca-hosted `agy-sessions`), and Cursor ACP.

## Before searching

One command refreshes the incremental index (~0.3–1s warm). Then search with `recall-fast`:

```bash
SKILL_DIR="${SKILL_DIR:-$HOME/.agents/skills/agent-history-search}"
bash "$SKILL_DIR/scripts/refresh.sh"
recall-fast "keyword" --json --limit 20
```

| Command | Cost | Use when |
|---|---|---|
| `refresh.sh` | ~0.5–1s warm | first search in a session |
| `refresh.sh --quick` | ~0s | the next search in the same session |
| `refresh.sh --full` | ~2 min | after schema/parser changes, or when old sessions seem to be missing |

Every step inside it is incremental: `recall-fast index` reads native logs (`codex`, `codex-archived`, `grok`, `dsh`, `pi`, `claude`, `cursor-agent`, `agy` + Orca AGY) and `~/.local/share/chat-history-text-backup/shards/` directly in Rust, while running only the 4 lightweight SQLite exporters (`mimo`, `opencode`, `devin`, `cursor-acp`).

Never build an index by hand, and never rebuild the source logs.

Filters:

```bash
recall-fast "keyword" --tag source:grok          # one tool only
recall-fast "keyword" --repo ~/code/project      # one project only
recall-fast "keyword" --since 7d                 # recent only
recall-fast show <session-id> --range <start>:<end>   # re-read a narrow slice
```

## Sources

| Source | How it is read | Storage |
|---|---|---|
| `claude` | built in | `~/.claude/projects` |
| `codex` | built in | `~/.codex/sessions` |
| `cursor` | built in | Cursor `state.vscdb` |
| `cursor-agent` | built in | `~/.cursor/projects` |
| `pi` | built in | `~/.pi/agent/sessions/<cwd>/` |
| `grok` | plugin | `~/.grok/sessions/<cwd>/<id>/chat_history.jsonl` |
| `kimi` | plugin | `~/.kimi-code/sessions/<ws>/session_<id>/agents/*/wire.jsonl` |
| `droid` | plugin | `~/.factory/sessions` |
| `omp` | plugin | `~/.omp/agent/sessions` |
| `codex-archived` | plugin | `~/.codex/archived_sessions` |
| `dsh` | plugin + export | `~/.recall/dsh/<id>.jsonl` ← `~/.dsh` |
| `mimo` | plugin + export | `~/.recall/mimo/<id>.jsonl` ← mimocode SQLite |
| `opencode` | plugin + export | `~/.recall/opencode/<id>.jsonl` |
| `devin` | plugin + export | `~/.recall/devin/<id>.jsonl` |
| `agy` | plugin + export | `~/.recall/agy/<id>.jsonl` ← Antigravity sqlite + IDE `.pb` |
| `cursor-acp` | plugin + export | `~/.recall/cursor-acp/<id>.jsonl` |

`sync_all_sessions.sh` produces the export-backed rows. The others are read
directly from the original logs.

Paseo runs the same CLIs, so one source can cover several Paseo provider names:

| source | covers |
|---|---|
| `claude` | claude, claude-cpa |
| `codex` | codex, cpa |
| `droid` | factory-droid and other Droid providers |
| `cursor-agent` | Cursor CLI chats |
| `cursor-acp` | Cursor ACP sessions (ids do not overlap with chats) |

## Search order

Name the harness when the user names it: add `--tag source:...`. Otherwise run
one global exact search first instead of starting from the current harness.
Ignore hits from the current session: the text the user just pasted is not
history evidence.

Widen in this order and stop as soon as the evidence answers the question:

1. Search the user's exact words, full file name, commit hash, or commit
   subject. Only when that returns nothing — or only weak title matches — split
   words, try synonyms, or add variants.
2. When the JSON snippet already answers, use it. Do not re-read the session.
3. For context, use the hit's `msg_idx` with
   `recall-fast show <session-id> --range <start>:<end>` for 3–5 messages around it.
4. Widen the range only when that still is not enough; read a whole session
   only when `msg_idx` cannot be located.

## Reporting

When the user wants the window, session, or resume id, lead with four lines and
no field names:

```text
{{window name or title}}
{{source harness}}
{{auto title}}
{{session ID}}
```

Write `unknown` for anything missing. Add 3–5 evidence lines after it when
useful: `source`, `role`, `session_id`, short snippet. `recall --json` has no
`path:line`; to quote the original, re-read a narrow `--range`.

For Cursor (`source:cursor-agent`) the JSON `title` is the sidebar name from
`~/.cursor/chats/<workspace>/<id>/meta.json`; the first user message is only a
fallback. Use that title in the first line instead of the raw first prompt.

When the user wants the original wording, skip the four-line block and quote
the hit.

## Resume commands

| Source | Command |
|---|---|
| Codex | `codex resume <id>` |
| Claude | `claude --resume <id>` |
| Grok | `grok --resume <id>` |
| Kimi | `kimi -S <id>` |
| pi | resume by session id |
| mimo | `mimo --session <id>` |
| DSH | `dsh --profile tui --resume <id>` |
| Droid | `droid resume <id>` |
| omp | `omp --resume <id>` |
| OpenCode | `opencode --session <id>` |
| Devin | `devin --resume <id>` |
| Antigravity | `agy --conversation <id>` |
| Cursor CLI chats | `cursor-agent --resume <id>` |
| Cursor ACP | `cursor-agent --resume <id>` |

## Commit attribution

"Which window made this commit?" is a session question, not a Git author
question.

```bash
recall-fast "<commit-hash-or-subject>" --json --limit 20
```

Trust hits that look like real `git commit` or commit-helper output. A chat that
merely mentions the hash is not the attribution. Never treat a hash the current
session just printed as evidence.

## Per-source notes

- `dsh`: DSH writes each session as a multi-frame zstd file
  (`~/.dsh/sessions/<cwd>/<id>/session.jsonl.zstd` or `session.vN.jsonl.zstd`).
  `scripts/sync_dsh_sessions.sh` decodes the highest version in each directory
  into `~/.recall/dsh/<id>.jsonl`; the Lua sandbox has no I/O and no
  decompressor, so decoding has to happen in the script. Set `DSH_LOG_TOOL` to
  reuse a richer DSH log tool. Torn tails are dropped, and the surviving prefix
  stays byte-identical as the log grows, which is what keeps the indexer's
  offset resume correct.
- `mimo`: mimocode keeps sessions in SQLite (`mimo db path`, default
  `~/.local/share/mimocode/mimocode.db`). `scripts/sync_mimo_sessions.mjs` (Node
  ≥ 22, `node:sqlite`) exports each session to `~/.recall/mimo/<id>.jsonl`,
  appending by a global `part.rowid` watermark; the watermark lives in
  `~/.recall/mimo/.sync-state.json`. Only text and tool calls are exported:
  reasoning, file blobs, and compaction frames are skipped. Resume with
  `mimo --session <id>`.
- `kimi`: the wire log records no cwd, so those sessions index with an empty
  project and `--repo` will not match them.
- `agy`: Antigravity text is extracted from protobuf; roles come through as
  `text`.
- The export caches under `~/.recall/<source>/` are disposable: delete one and
  the next `sync_all_sessions.sh` rebuilds it. They are also large (the DSH one
  reaches several GB on a busy machine), so do not treat them as permanently
  free space.

## Do not

- Do not edit or write to any source log; this skill is read-only.
- Do not copy transcripts into a second database.
- Do not point the search at the disposable index files directly;
  `~/.recall/index.sqlite` is a rebuildable excerpt index, so a broken one is
  fixed with `recall index`.
- Backups are not this skill's job; it only searches.
