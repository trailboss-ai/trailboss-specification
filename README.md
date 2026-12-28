# Trailboss specification

The formats a program can rely on when it works with [Trailboss](https://github.com/trailboss-ai/trailboss): the `--json` output of the commands a wrapper uses, and the local server that answers them over HTTP. Write a wrapper (a terminal-app plugin, a status bar, a dashboard) against these, and a CLI update won't break it without a new `api` (see [VERSIONING.md](VERSIONING.md)).

- [CLIENTS.md](CLIENTS.md): building a client (a dashboard, a plugin, a status bar) on these: checking the CLI, reading, acting, and what a client must never do.
- [VERSIONING.md](VERSIONING.md): what can change, what can't, and how a wrapper checks the CLI it found.
- [json/](json/): a JSON Schema per command (`<command>.schema.json`) and examples made from synthetic data (`examples/`).
- [serve/](serve/): the protocol of `trailboss serve`, the local server whose endpoints answer what the commands print with `--json`.
- [mcp/](mcp/): `trailboss mcp`, the MCP server that gives coding agents memory and recall, and its tools' schemas.

The schemas cover what a wrapper needs, not every field a command prints: a field or command that isn't here may change or go without notice. Need one that isn't here? Ask in [trailboss-ai/trailboss](https://github.com/trailboss-ai/trailboss/issues), saying what your wrapper would do with it.

The files here are published from the CLI's own repository, whose tests check its output against them; changes come from there, so pull requests here can't be merged. Report problems in [trailboss-ai/trailboss](https://github.com/trailboss-ai/trailboss/issues).

License: MIT ([LICENSE](LICENSE)).
