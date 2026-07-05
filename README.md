# Reply.io Agent Skill

Run your Reply.io sales outreach from an AI agent — import prospects, launch sequences, answer replies, and analyze performance. Works with Claude Code, Claude Desktop, and any agent platform that supports [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills).

![Reply.io](https://img.shields.io/badge/Reply.io-API%20v3-blue)
![CLI](https://img.shields.io/badge/execution-reply--cli-black)
![License](https://img.shields.io/badge/license-MIT-green)

## What it does

The skill teaches an agent four end-to-end sales workflows, executed through the [reply CLI](https://github.com/replyio/reply-cli) (`reply-cli` on npm):

| Workflow | Example prompt |
|---|---|
| **Import prospects** | *"Import this CSV, skip duplicates, and put them in a 'SaaS Founders' list"* |
| **Launch outreach** | *"Add those contacts to my Q3 sequence and start it"* |
| **Manage replies** | *"Show me interested replies from this week and help me respond"* |
| **Analyze performance** | *"Which sequences are underperforming? What should I change?"* |

Plus any one-off operation the CLI supports (list sequences, get a contact, pause a campaign, …).

## Architecture

```
AI agent (Claude Code, …)
   ↓  reads SKILL.md → picks a workflow
Reply.io Agent Skill (this repo — markdown, no runtime code)
   ↓  shells out with --json
reply CLI (npm: reply-cli)
   ↓  Bearer auth, retries, rate-limit handling
Reply.io v3 API
```

The skill contains **no code** — it's instructions. All execution, auth, pagination, and error handling live in the CLI, so behavior is deterministic and testable.

## Installation

1. **CLI** (recommended; otherwise the skill falls back to `npx -y reply-cli`):
   ```bash
   npm install -g reply-cli
   ```
2. **API key** — create one in Reply → **Settings → API Keys**, then:
   ```bash
   export REPLY_API_KEY=your-key        # or put it in a .env file
   ```
3. **Skill** — for Claude Code, clone into your skills directory:
   ```bash
   git clone https://github.com/replyio/reply-skill.git ~/.claude/skills/reply
   ```
   Other platforms: copy this folder wherever the platform loads skills from.

Verify: ask the agent *"check my Reply.io connection"* → it runs `reply auth whoami`.

## Safety model

The skill never performs these without your explicit confirmation in the conversation:

- starting or archiving a sequence
- sending any reply or message
- deleting contacts
- bulk imports and bulk sequence add/remove (a `--dry-run` preview is shown first)

Read-only operations (lists, stats, inbox reading) run without confirmation. The CLI enforces the same rule mechanically: without a TTY, write commands refuse to run unless `--yes` is passed — and the skill only passes `--yes` after you approve.

## Repository layout

```
SKILL.md                     entry point: setup, conventions, safety rules, routing
workflows/
  import-prospects.md        CSV → dry-run → confirm → import → verify
  launch-outreach.md         accounts → sequence → contacts → confirm → start → verify
  manage-replies.md          triage inbox → thread context → draft → confirm → send
  analyze-performance.md     reports + stats → diagnosis → recommendations
references/
  cli.md                     full CLI command reference for agents
  errors.md                  error codes, recovery, partial failures, scopes
```

## Version 1 scope & limitations

- **Prospect search and enrichment are not included** — those Reply.io v3 API endpoints aren't generally available yet. The skill says so instead of pretending.
- Complex sequence-step editing (A/B variants, LinkedIn steps on existing sequences) is handed off to the Reply app.
- One workspace per `REPLY_API_KEY`; multi-account switching isn't handled.

## Extending

Add a workflow: create `workflows/<name>.md` (steps + CLI commands + confirmation points) and add one routing row to the table in `SKILL.md`. Keep SKILL.md short — details belong in the workflow file. If a needed operation is missing from the CLI, add it to [reply-cli](https://github.com/replyio/reply-cli) rather than calling the API from the skill.

## License

MIT © Reply.io
