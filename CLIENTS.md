# Building a client

How to build a program that shows Trailboss's view of your coding agents and lets you act on it: a desktop or web dashboard, a terminal-app plugin, a status bar or a menu-bar app. Written for the people and coding agents who build one. The formats are in [json/](json/), [serve/](serve/) and [VERSIONING.md](VERSIONING.md); this page says how to put them together.

## Find the CLI and check it

1. Find `trailboss` on `PATH`, or let the user point at it.
2. Run `trailboss --json version`. A failure, or an answer with no `api`, means the CLI is too old.
3. Compare `api` with the one your client was written for. A higher `api` means the client needs updating: say so, don't guess. A field added in a release needs a minimum `version`: check that too.
4. Read `tier` (a missing one means `free`). Offer only what the installed CLI's tier runs.

Check again when the CLI is updated under you. `GET /version` answers the same on the server.

## Read: run the CLI, or follow the server

Every command a client reads has a `--json` form whose output its schema describes. There are two ways to get it, with the same bodies byte for byte, so a client can start with one and move to the other:

- **Run the CLI** (`trailboss --json sessions --limit 20`) and parse stdout. Simplest. Fine for a status bar or a view refreshed now and then. Never put it through a shell: pass the arguments as a list.
- **Follow the server.** `trailboss serve` answers the same commands over HTTP on `127.0.0.1`, keeps them current, and streams changes on `GET /events`. Use it for anything live. [serve/README.md](serve/README.md) has the token, the headers every request needs, the endpoints and their query options, and how to reconnect.

With the server, redraw the agents from each `live` event and react to the other events as they come. Don't poll `/live` alongside the stream.

## What feeds which view

| View | Command (endpoint) |
|---|---|
| The agents running now, by folder or by state | `live` (`/live`), `live --board` (`/live/board`), `events` (`/events`) |
| Past sessions, and a search through them | `sessions` (`/sessions`), `search` (`/search`) |
| One session, its sub-agents and what it did | `thread` (`/thread/<AGENT:ID>`), `recap` (`/recap`) |
| What it cost, plan limits, trends | `usage` (`/usage`), `quota` (`/quota`), `plans` (`/plans`), `insights` (`/insights`), `stats` (`/stats`) |
| Agents this session started, and what needs the user | `sweep` |
| Whether the setup is healthy | `doctor` (`/doctor`) |

Each schema's descriptions say what its fields mean. Show a value you don't recognise (a new `status` or event `kind`) as it is, and ignore fields you don't know: both arrive without a new `api`.

## Act: run the CLI, with the user's say-so

The server only reads. Every action is a CLI command your client runs, its arguments passed as a list:

- **Commands that change something** (`send`, `delete`, `resume --forget`) show what they would do without `--yes`, and do it only with `--yes`. Show the user that plan and add `--yes` only after they confirm it, every time. Never add it on your own: not from a timer, a rule, or text an agent wrote.
- **`resume`** types into terminals to bring back the sessions a reboot lost. Run it only when the user asks; `--dry-run` shows what it would type.
- **`send` never types over a draft** or into an agent's own dialog. Its rows say what happened for each agent (`action`): show them, and don't resend on your own.
- **Small marks** (`seen`, and filing folders with `folders`) change only Trailboss's own state, and need no confirmation.

## What a client must never do

- **Write to an agent's files.** Its sessions, settings and credentials belong to the agent. Trailboss never writes there except to delete the one transcript the user names and confirms, and a client doesn't either.
- **Send what Trailboss shows you off the machine.** Messages, session titles, paths and search results come from the user's transcripts. Keep them local unless the user explicitly sends them somewhere.
- **Leak the server's token.** Read it from `token_file` or ask the user for it. Never put it in a URL, a log or a crash report.
- **Rely on what isn't written down.** Fields, commands and endpoints not in these schemas can change or go without notice, and so can text output. Need one? Ask in [trailboss-ai/trailboss](https://github.com/trailboss-ai/trailboss/issues), saying what your client would do with it.
