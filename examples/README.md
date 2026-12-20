# JackedIN MCP client config examples

JSON files cannot hold comments, so read this first.

## Before the first MCP tool call

1. Accept the EULA: `jackedin eula accept` (or `jackedin-cli eula accept` on headless Linux). Otherwise MCP tool calls return `eula_not_accepted`.
2. Turn on the Local API in JackedIN Settings and keep JackedIN (or `jackedin headless`) running.
3. Replace `paste-the-token-from-settings` with the API token. Never share a config that holds the real token.

## Choosing `"command"`

- MCP clients often do not inherit your shell `PATH`. Either set `"command"` to the **full absolute path** of the binary, or add the binary's directory to the `PATH` the client sees. A bare `"jackedin"` fails after a portable install.
- **Headless Linux** (no WebKit/GTK desktop libraries): the main `jackedin` binary cannot start. Use `jackedin-cli`, for example `"command": "/opt/jackedin/jackedin-cli"`, `"args": ["mcp"]`.
- **Windows:** use `jackedin.com`, not `jackedin.exe`. In JSON, use forward slashes or doubled backslashes.

The JSON files below use `/full/absolute/path/to/jackedin` as a placeholder. Replace it with the full absolute path on your system (on headless Linux, the path to `jackedin-cli`).

| File | Client |
|---|---|
| `cline_mcp_settings.json` | Cline (CLI: `~/.cline/data/settings/cline_mcp_settings.json`) |
| `claude_desktop_config.json` | Claude Desktop |
| `cursor-mcp.json` | Cursor |
| `vscode-mcp.json` | VS Code |
