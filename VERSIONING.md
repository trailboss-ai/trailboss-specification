# Versioning

How the CLI's machine-readable output changes, so a frontend (the Herdr mod, a tmux plugin, your own script) knows what it can rely on.

## What a frontend checks

`trailboss --json version` returns:

```json
{ "version": "0.4.0", "api": 1, "tier": "free" }
```

- **`version`** is the CLI's release. A frontend that needs a field added in some release says so as a minimum version ("needs Trailboss ≥ 0.4.0") and checks it.
- **`api`** is the version of the `--json` output as a whole. It goes up only for an incompatible change (below). A frontend states the `api` it was written for and treats a higher one as "this frontend needs updating".
- **`tier`** is `free` or a paid tier's name. A command in a paid tier refuses on free (its schema says it's paid); a wrapper leaves its controls out there. Older CLIs print `tier` only on a paid tier: treat a missing one as free.
- A CLI older than the `version` command has no `api`: treat it as too old.

## What can change without a new `api`

- **New fields** in an object, and **new commands**. Frontends must ignore fields they don't know. Schemas never forbid extra fields for this reason.
- **New values** where a field holds one of a set of strings (a `status`, an event `kind`, a resume `action`). Frontends must handle a value they don't know, usually by showing it as is.
- **A field becoming nullable** that wasn't before, only when it's documented in the CHANGELOG. (Prefer adding a new field.)

## What needs a new `api`

- Renaming or removing a field or a command.
- Changing a field's type or meaning (a cost in dollars becoming cents, an array becoming an object).
- Changing the top-level shape of a command's output (an array becoming an object).

When `api` goes up, the CHANGELOG lists every incompatible change under **Changed** or **Removed**, and the previous behaviour stays available for at least one minor release where that's possible.

## Where it's written down

- `json/<command>.schema.json`: a [JSON Schema](https://json-schema.org/) (draft 2020-12) of a command's `--json` output. A command with several forms has one per form, named after it (`live --board` is `live-board`, `queue rm` is `queue-rm`, `thread --tree` is `thread-tree`, `review AGENT:ID` is `review-session`); `until ls`, `until pause`, `until resume` and `until stop` share `until-ls`.
- `json/examples/<name>.json`: an example of each, made from synthetic data. `<name>` is the schema's name, optionally followed by `-<variant>` (`usage-by-day` is an example of `usage`).
- `serve/README.md`: the endpoints of `trailboss serve`, each answering one command's `--json`; they follow the same rules (an endpoint or query option is added, never renamed or removed without a new `api`).
- The CLI's tests check its real output on synthetic data against these schemas on every run.

The schemas cover what wrappers use. The rules above hold for every field and command they list; one they don't list isn't covered.

## Changing the output

A field is added to a schema here before a CLI release prints it, and wrappers that use it raise the minimum version they need. An incompatible change raises `api`, following the rules above.
