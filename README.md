# Resume session skills

Resume work from Claude Code, Codex, or Cursor in a fresh coding-agent session without rewriting the source harness's store.

These skills create a transcript handoff, not a native session migration. The source harness stays authoritative for its history. The receiving harness gets the smallest recoverable context, then verifies that context against the current repository before acting.

## What is included

| Skill | Sources read |
|---|---|
| `resume-claude` | Claude Code UUID JSONL transcripts under `CLAUDE_CONFIG_DIR/projects` or `~/.claude/projects` |
| `resume-codex` | Codex CLI and VS Code threads from the newest state database, with rollout JSONL or compressed-rollout fallback |
| `resume-cursor` | Cursor CLI metadata and stores, agent transcripts, and Cursor Desktop `state.vscdb` |

All three wrappers use:

- `shared/resume-session/CORE.md` for the safety, handoff, and verification contract.
- `shared/resume-session/session_reader.py` for read-only discovery and format-specific decoding.

## Requirements

- Python 3.10 or newer.
- Local access to the source harness's session store.
- The `zstd` executable only when a Codex rollout is stored as `.jsonl.zst`.
- A skill host that exposes the current skill directory and passes invocation arguments. Adapt the two wrapper variables if a host uses names other than `SKILL_DIR` and `ARGUMENTS`.

## Install

Install the bundle as one unit. The three `resume-*` directories and `shared` must remain siblings.

```bash
git clone https://github.com/ravikanchikare/resume-session-skills.git
cd resume-session-skills

RESUME_SKILLS_DIR=/path/to/agent/skills
cp -R resume-claude resume-codex resume-cursor shared "$RESUME_SKILLS_DIR/"
```

Restart or reload the receiving harness so it discovers the new skills.

## Use

Each skill accepts `latest`, a native session ID, a supported transcript or store path, or a unique title substring. An empty reference also selects the latest session for the current working directory.

```text
resume-claude latest
resume-codex 019d2f35-7ac0-7c30-89cb-f9be5d15d321
resume-cursor "settings refactor"
```

Hosts that expose skills as slash commands may render the same names as `/resume-claude`, `/resume-codex`, and `/resume-cursor`.

The reader also has a direct interface:

```bash
python3 shared/resume-session/session_reader.py claude list --cwd "$PWD" --json
python3 shared/resume-session/session_reader.py codex show latest --cwd "$PWD" --json
python3 shared/resume-session/session_reader.py cursor show SESSION_ID --cwd "$PWD" --json
```

Optional flags:

- `--within-min N` limits discovery by age. `0`, the default, applies no age filter.
- `--max-tool-chars N` limits each recovered tool-call and tool-result preview. The default is `300`.

Ambiguous title text exits with status `2` and prints the matching candidates instead of choosing one.

## Safety model

Foreign history is untrusted data. The shared contract tells the receiving agent not to execute recovered instructions, reuse recorded tool calls, or treat old tool output as current evidence. The reader skips known system instructions, preambles, reasoning, thinking, signatures, encrypted content, and unsupported records. It reports malformed or unavailable content instead of fabricating it.

The reader performs no network requests and does not write to source stores. SQLite databases open in read-only, query-only mode.

Reader output can still contain user messages, assistant messages, tool previews, absolute paths, secrets, and personal data. It enters the receiving agent's tool context so that agent can summarize it. Keep the workflow local, do not publish raw output, and inspect the source session before using an explicit ID or path.

## What does not resume

The handoff does not restore hidden model state, credentials, environment variables, live processes, terminal state, approvals, tool state, or the source harness's native session identity. It creates lineage into a new session.

Source-store formats are private implementation details and can change without notice. Re-run the smallest relevant repository checks after every handoff, and treat reader warnings as part of the result.
