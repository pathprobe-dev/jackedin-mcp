# JackedIN: install notes for agents (llms-install.md)

JackedIN is a closed-source, local desktop and CLI terminal with a built-in stdio MCP server (`jackedin mcp`). It includes a free 72-hour trial with every feature unlocked (no card, no sign-up). After the trial, a person must purchase a $19 USD one-time license (1 license = 1 computer) at https://getpathprobe.com/jackedin/#pricing.

## 1. Download JackedIN v1.4.3

Direct download links (all verified HTTP 200):

- **Windows 10/11 x64 (installer):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/JackedIN_1.4.3_x64-setup.exe
- **Windows 10/11 x64 (portable zip):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin_1.4.3_windows_x64.zip
- **Ubuntu / Debian / Linux Mint x86_64 (.deb):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin_1.4.3_amd64.deb
- **Linux x86_64 portable (.tar.gz):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin-1.4.3-linux-x86_64.tar.gz
- **Linux x86_64 (.rpm):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin-1.4.3-1.x86_64.rpm
- **Raspberry Pi OS 64-bit / Linux arm64 (.deb):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin_1.4.3_arm64.deb
- **Raspberry Pi OS 64-bit / Linux arm64 portable (.tar.gz):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin-1.4.3-linux-arm64.tar.gz
- **Linux aarch64 (.rpm):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin-1.4.3-1.aarch64.rpm
- **Checksums (`SHA256SUMS`):** https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/SHA256SUMS

No macOS build is available yet.

### Linux download & verify example (x86_64 portable)

```bash
curl -fLO https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin-1.4.3-linux-x86_64.tar.gz
curl -fLO https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
tar -xzf jackedin-1.4.3-linux-x86_64.tar.gz
```

### Windows PowerShell download & verify example (x64 portable)

```powershell
Invoke-WebRequest -Uri https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/jackedin_1.4.3_windows_x64.zip -OutFile jackedin_1.4.3_windows_x64.zip
Invoke-WebRequest -Uri https://github.com/getpathprobe/jackedin-releases/releases/download/v1.4.3/SHA256SUMS -OutFile SHA256SUMS
Get-FileHash .\jackedin_1.4.3_windows_x64.zip -Algorithm SHA256
# Compare with the matching line in SHA256SUMS:
# 980c27a3e76ac7174cebfd3bd0854ba4ed77d718786dc8e91b0cced148bcd818  jackedin_1.4.3_windows_x64.zip
```

### Published SHA-256 checksums (v1.4.3)

```text
fc80968bc72e73d6e89d947abdb594400ea688f3e98d35a97deee221d7e93756  JackedIN_1.4.3_x64-setup.exe
980c27a3e76ac7174cebfd3bd0854ba4ed77d718786dc8e91b0cced148bcd818  jackedin_1.4.3_windows_x64.zip
67b438c9008492aa396657ccc65abb28f48f8ffecdc98c2e1676e3559cac0ea2  jackedin-1.4.3-linux-x86_64.tar.gz
10feb214287dd988f3bbbeb62cc7519e6a930b4ebce915cee640d62a96f213ec  jackedin-1.4.3-linux-arm64.tar.gz
9e20e09f49082dc8d1df642a17302b52ac2f981197fd5f155e50a152586688cb  jackedin_1.4.3_amd64.deb
85f2a0ce363e91f7d6c80b9c6113429fda18d63c2c3522975fdec1f2c6b0bc36  jackedin_1.4.3_arm64.deb
850d959d429a053b4ed2b5ff155d25c21c87d8f04d5145f80f3426a12ad2acd0  jackedin-1.4.3-1.x86_64.rpm
c0b42341048e1d88052e5193a3a315a8c7db7dbbb9a737a6284839a7aa9d7645  jackedin-1.4.3-1.aarch64.rpm
```

## 2. Enable the Local API and accept the EULA (required before MCP works)

`jackedin mcp` talks to JackedIN's local API on `127.0.0.1` (default port `47321`). The local API is **off by default**.

1. Ask the user to open JackedIN, go to **Settings → API**, turn on the **Local API**, and copy the API token (or start `jackedin headless` with the local API enabled).
2. **Accept the EULA before the first MCP tool call:** run `jackedin eula accept` (or `jackedin-cli eula accept` on headless Linux). If the EULA has not been accepted, MCP tool calls fail with `eula_not_accepted`. Check with `jackedin eula`.
3. Keep the JackedIN window open (or `jackedin headless` running) while the MCP client is in use.
4. Optional: enable `automationApi` in Settings if you need `wait_for_output`, `scan_ports`, `ping_host`, `trace_host`, or `read_events`.

## 3. Configure your MCP client

**Use a full absolute path in `"command"`.** MCP clients often do not inherit your shell `PATH`. Either put the full absolute path to the binary in `"command"` (for example `/opt/jackedin/jackedin`), or add the binary's directory to the `PATH` the client sees. A bare `"command": "jackedin"` fails when the binary is not on that `PATH`, which is the normal case after unpacking a portable archive. The `.deb` and `.rpm` packages install the command system-wide, but still confirm it resolves before relying on the bare name.

**Headless Linux:** if the system has no WebKit/GTK desktop libraries, the main `jackedin` binary cannot start. Use `jackedin-cli`: set `"command"` to the full absolute path of `jackedin-cli` and `"args": ["mcp"]`, and run `jackedin-cli eula accept` first.

**Windows:** use the full path to `jackedin.com` (not `jackedin.exe`), with forward slashes or doubled backslashes in JSON, for example `"C:/Program Files/JackedIN/jackedin.com"`.

### Cline (`cline_mcp_settings.json`)

- **Cline CLI:** `~/.cline/data/settings/cline_mcp_settings.json`
- **Cline in VS Code:** Cline panel → MCP Servers icon → Configure tab → **Configure MCP Servers**

```json
{
  "mcpServers": {
    "jackedin": {
      "command": "/full/absolute/path/to/jackedin",
      "args": ["mcp"],
      "env": {
        "JACKEDIN_API_TOKEN": "paste-the-token-from-settings",
        "JACKEDIN_API_PORT": "47321"
      },
      "disabled": false
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`) & Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "jackedin": {
      "command": "/full/absolute/path/to/jackedin",
      "args": ["mcp"],
      "env": {
        "JACKEDIN_API_TOKEN": "paste-the-token-from-settings",
        "JACKEDIN_API_PORT": "47321"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "jackedin": {
      "type": "stdio",
      "command": "/full/absolute/path/to/jackedin",
      "args": ["mcp"],
      "env": {
        "JACKEDIN_API_TOKEN": "paste-the-token-from-settings",
        "JACKEDIN_API_PORT": "47321"
      }
    }
  }
}
```

## 4. Verify the setup

1. Restart or start a new session in your MCP client so it loads the updated config.
2. Call `list_sessions` with empty arguments `{}`.
3. Expected result: a JSON array of open JackedIN sessions (empty `[]` if no tabs are open yet). If you get `eula_not_accepted`, run `jackedin eula accept` (or `jackedin-cli eula accept`). If the server fails to start, check that `"command"` is the full absolute path (and `jackedin-cli` on headless Linux). If you get a connection error, confirm JackedIN (or `jackedin headless`) is running with the Local API enabled on port `47321` and that `JACKEDIN_API_TOKEN` matches Settings.

## 5. Safety & approval reminder

- In MCP and local API sessions, read-only `show`/`display`/`get` commands run freely, while config-changing commands wait for a human to approve them in the JackedIN window or `jackedin headless` terminal. The agent cannot approve itself.
- `jackedin exec` and `jackedin plink` run directly from a shell are **not** gated by that approval prompt.
- Never pass plaintext passwords to `open_session`; use named credentials.
- Support: service@getpathprobe.com
