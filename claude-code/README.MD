# Claude Code MCP setup

Copy one of these examples into your Claude Code MCP config and fill in `KSEF_NIP`/`KSEF_TOKEN`.

- Windows: `.mcp.json.windows.example` — uses `cmd /c npx` (required, see below)
- macOS / Linux: `.mcp.json.unix.example` — uses `npx` directly

## Why Windows needs `cmd /c`

If you configure `"command": "npx"` directly on Windows, Claude Code logs:

```
Server stderr: '{"method":"initialize"' is not recognized as an internal or external command
Connection timeout triggered after 30000ms
```

Node's `child_process.spawn` cannot launch `npx.cmd` without a shell on Node ≥20.12 (CVE-2024-27980). With `shell: true`, the chain becomes `cmd.exe → npx.cmd → npm → node → ksef-mcp.cmd → node`, and stdin ends up attached to `cmd.exe`, which interprets the JSON-RPC messages as commands.

Wrapping with `"command": "cmd", "args": ["/c", "npx", ...]` collapses that into one well-defined invocation: `cmd.exe` runs once with `/c`, exits when `npx` exits, and stdin flows through to node.
