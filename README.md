# AgenteAgenda

[![tests](https://github.com/lucasmsorrentino/AgenteAgenda/actions/workflows/tests.yml/badge.svg)](https://github.com/lucasmsorrentino/AgenteAgenda/actions/workflows/tests.yml)
&nbsp;·&nbsp; [Leia em português](README.pt-BR.md)

A personal agent that runs my agenda from Telegram. I write in plain Portuguese ("book the dentist Wednesday at 2pm", "every Mon, Wed and Fri"), and it turns that into Google Calendar events, tasks and notes in my knowledge base, classifies them, reminds me, and answers questions about what is on my plate.

It runs as a single local Python process, with no web server and no cloud deployment.

```mermaid
flowchart LR
  U([Me on Telegram]) -->|/ia free text, /novo, /buscar| B[Telegram bot<br/>allowlist]
  B --> S[Services<br/>parser · classifier · search<br/>recurrence · reminders]
  S -->|claude -p, JSON out| L[[LLM via Claude Code<br/>headless]]
  L -->|clamped to a closed taxonomy| S
  S <--> C[(Google Calendar<br/>source of truth)]
  S <--> K[(Knowledge store<br/>Obsidian vault or Anytype)]
  C -. diff sync every 6 h .-> K
  T[APScheduler] -->|reminders every 10 min,<br/>morning summary, evening recap| B
```

## What is interesting here

- **One LLM call per message, with guardrails.** `/ia` turns free text into a structured action (create, edit, cancel, note) and its labels in a single call. The model's JSON is parsed defensively (prose, code fences, stray braces) and every label is clamped to a closed taxonomy in [`config/labels.py`](config/labels.py), so an invented area or priority falls back to a safe default instead of polluting the data.
- **The calendar is the source of truth.** [`services/calendar_sync.py`](services/calendar_sync.py) mirrors events into the knowledge store by diffing Google's `updated` timestamps: new events are created, changed ones patched, missing ones deleted. Edits made from the bot trigger an incremental sync of only the touched events, which avoids false deletes.
- **Pluggable knowledge store.** Obsidian (plain markdown with YAML front matter) is the default; Anytype's local API is kept as an alternative behind the same interface ([`integrations/knowledge.py`](integrations/knowledge.py)).
- **Natural-language recurrence.** Portuguese phrases such as `dias úteis`, `mensal dia 15` or `semanal até 30/06` become RFC 5545 RRULEs ([`services/recurrence.py`](services/recurrence.py)). Editing a recurring event asks whether the change applies to one instance or the whole series.
- **No API key.** LLM calls go through the Claude Code CLI in headless mode (`claude -p --output-format json`), using an existing subscription.
- **Built to stay up.** A file lock prevents two pollers on the same bot token, crashes restart with exponential backoff, and it runs as a `systemd --user` service.

## Commands

| Command | What it does |
| --- | --- |
| `/ia <free text>` | Parses a request in plain language and creates, edits or cancels events, tasks and notes, already classified. |
| `/buscar <question>` | Answers questions about tasks, notes and the calendar (last 7 days, next 60), citing the items it used. |
| `/classificar` | Classifies every unclassified item in one batched call. |
| `/novo`, `/editar`, `/cancelar`, `/agenda` | Structured event commands, with scope prompts for recurring events. |
| `/add`, `/done`, `/prazos`, `/today` | Tasks and deadlines grouped by urgency. |
| `/note`, `/recap`, `/sync`, `/allowlist` | Quick notes, evening recap, manual sync and access control. |

User-facing messages are in Portuguese; code, comments and logs are in English.

## Run it

Requires Python 3.11+, the [Claude Code CLI](https://docs.claude.com/claude-code) signed in, a Google Cloud OAuth desktop client with the Calendar API enabled, and a Telegram bot token.

```bash
git clone https://github.com/lucasmsorrentino/AgenteAgenda.git
cd AgenteAgenda
python -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env                       # fill in tokens and the vault path
.venv/bin/python scripts/setup_google.py   # one-time OAuth flow
.venv/bin/python scripts/run_bot.py
```

## Tests

```bash
.venv/bin/python -m pytest -q
```

104 unit tests cover recurrence parsing, JSON extraction from model output, taxonomy clamping and batching, sync state migration, the Anytype client (with `httpx.MockTransport`) and the Telegram command parsers. They run on every push in GitHub Actions.

## Project layout

```
config/        settings from environment, closed taxonomy
integrations/  Telegram, Google Calendar, Obsidian and Anytype clients, store factory
services/      parser, classifier, search, sync, recurrence, reminders, summaries
scripts/       entry points (bot, standalone jobs, one-time setup)
tests/         pytest suite
```

Secrets are read from environment variables only; `.env`, OAuth tokens and logs are git-ignored.

## License

[MIT](LICENSE)
