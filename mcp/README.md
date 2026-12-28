# The MCP server

`trailboss mcp` is an [MCP](https://modelcontextprotocol.io) server for the coding agent that starts it: memory (what earlier sessions learned) and recall (what was said in past sessions). An agent's MCP settings run it as a command, `trailboss mcp`, in the agent's folder; `--dir` names another folder.

- **Transport:** JSON-RPC 2.0 over stdin and stdout, one message per line. It answers `initialize`, `ping`, `tools/list` and `tools/call`; notifications get no reply.
- **Protocol versions:** `2025-11-25`, `2025-06-18`, `2025-03-26` and `2024-11-05`. It answers with the version the client asked for when it speaks it, else the newest.
- **Tools:** [tools.json](tools.json) is what `tools/list` returns with memory on. With memory off for the folder, `replay` and `note`'s `backing` and `anchors` aren't offered, and `brief`, `read` and `note` answer with how to turn memory on. `recall` works either way.
- **What the agent can't choose:** the folder (where it was started), whose memory it reads and writes (the user's), and which sessions `recall` searches (those in the same repository, or below the folder outside one). Ending a session and the user's judgments (vouching for or overturning a finding) aren't tools.
- **Errors:** a refusal the agent can act on (a secret in a note, a finding without backing, memory off) is a tool result with `isError: true`. A malformed message, an unknown method or tool, or a missing argument is a JSON-RPC error.

Tools and their arguments follow [VERSIONING.md](../VERSIONING.md) as the `--json` output does: new tools and new optional arguments can arrive in any release; renaming or removing one needs a new `api`.
