# JackedIN: SSH, Telnet and serial terminal with a local MCP server (docs and config examples)

> Prompt-aware SSH, Telnet and serial console terminal for Windows, Linux and Raspberry Pi, with a built-in local stdio MCP server for AI agents. Free 72-hour trial (every feature unlocked, no card), then $19 USD one-time (1 license = 1 computer).

**This repository has documentation and config examples only. JackedIN is commercial, closed-source software; no source code is published here.** Download JackedIN v1.5.0 from https://getpathprobe.com/jackedin/#download or the direct links below.

<p align="center"><img src="assets/jackedin-logo-400.png" alt="JackedIN logo" width="160"></p>

This README describes JackedIN **1.5.0** and aligns with https://getpathprobe.com/jackedin/ai-agents/ and https://getpathprobe.com/.well-known/mcp.json.

- Product page: https://getpathprobe.com/jackedin/
- AI agent setup guide: https://getpathprobe.com/jackedin/ai-agents/
- Well-known MCP manifest: https://getpathprobe.com/.well-known/mcp.json
- Official MCP Registry name: `com.getpathprobe/jackedin` ([registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=com.getpathprobe))
- llms.txt: https://getpathprobe.com/jackedin/llms.txt
- Install notes for agents: [llms-install.md](llms-install.md)
- Support: service@getpathprobe.com

## What it does

JackedIN is an SSH, Telnet and serial console terminal built for working on routers, switches, firewalls, Linux hosts and serial consoles. When an AI agent pipes commands into raw SSH or `plink`, end-of-file often closes the session while the device is still paging (`--More--`) or printing a CLI error.

JackedIN waits until the device prompt returns, pages through `--More--` and `---(more)---` markers, and returns the complete output as structured JSON. Built-in vendor profiles cover Cisco IOS/NX-OS, Junos, Arista, Nokia, MikroTik and more.

Highlights in **1.5.0**:
- **Persistent & one-shot connection modes** with configurable idle timeout.
- **ToolTweak-enriched 17-tool MCP server** with descriptions, annotations, `outputSchema`, and custom SSH `port` support.
- **Prod/lab device tagging, two-person change control, per-session scoping, and `jackedin audit export`** (`jsonl`, `csv`, human).
- **Dropbear SSH compatibility** (`--ignore-shell-refusal`), **native TL1** (`--protocol tl1`), **custom SSH ports everywhere** (`plink -P`), and privacy hardening.

Also carried forward from 1.4.x:

- **Built-in local stdio MCP server (`jackedin mcp`):** connects to JackedIN's localhost API on `127.0.0.1` only. No hosted endpoint, no cloud relay.
- **Prompt-aware execution:** waits for the device prompt between commands, handles pagers, supports pacing (`lineDelayMs`, `charDelayMs`, `waitForEcho`) for slow serial consoles.
- **Post-quantum SSH key exchange:** prefers hybrid `mlkem768x25519-sha256` (OpenSSH 10 default) with automatic fallback to `curve25519-sha256`, plus `--legacy-device` for older gear.
- **Human approval in MCP and local API sessions:** read-only show-type commands run freely; config-changing commands wait for a person to approve them.
- **Cross-platform:** Windows 10/11 x64 (Azure Trusted Signed), Ubuntu/Debian/Mint x86_64 and arm64, RPM x86_64 and aarch64, and Raspberry Pi OS 64-bit. No macOS build yet.

## Downloads (v1.5.0)

Verify every download against `SHA256SUMS`. See [llms-install.md](llms-install.md) for checksum commands.

| Platform | Direct download |
|---|---|
| Windows 10/11 x64 (installer) | https://downloads.getpathprobe.com/jackedin/v1.5.0/JackedIN_1.5.0_x64-setup.exe |
| Windows 10/11 x64 (portable zip) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin_1.5.0_windows_x64.zip |
| Ubuntu / Debian / Linux Mint (x86_64 .deb) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin_1.5.0_amd64.deb |
| Linux x86_64 (portable .tar.gz) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin-1.5.0-linux-x86_64.tar.gz |
| Linux x86_64 (.rpm) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin-1.5.0-1.x86_64.rpm |
| Raspberry Pi OS 64-bit / Linux arm64 (.deb) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin_1.5.0_arm64.deb |
| Raspberry Pi OS 64-bit / Linux arm64 (portable .tar.gz) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin-1.5.0-linux-arm64.tar.gz |
| Linux aarch64 (.rpm) | https://downloads.getpathprobe.com/jackedin/v1.5.0/jackedin-1.5.0-1.aarch64.rpm |
| Checksums (`SHA256SUMS`) | https://downloads.getpathprobe.com/jackedin/v1.5.0/SHA256SUMS |
| Minisign signature (`SHA256SUMS.minisig`) | https://downloads.getpathprobe.com/jackedin/v1.5.0/SHA256SUMS.minisig |
| Verification guide (`VERIFY.md`) | https://downloads.getpathprobe.com/jackedin/v1.5.0/VERIFY.md |
| Release notes (`RELEASE_NOTES.md`) | https://downloads.getpathprobe.com/jackedin/v1.5.0/RELEASE_NOTES.md |

## Quickstart

1. Install JackedIN v1.5.0 (72-hour full trial starts with no card and no sign-up).
2. Turn on the **Local API** in JackedIN **Settings** (it is off by default, bound to `127.0.0.1`, default port `47321`) and copy the Bearer token.
3. **Accept the EULA before the first MCP tool call.** Run `jackedin eula accept`, or `jackedin-cli eula accept` on a headless Linux system. If the EULA has not been accepted, MCP tool calls fail with `eula_not_accepted`.
4. Leave the JackedIN window open, or run `jackedin headless` with the local API enabled.
5. Add the MCP server to your client (ready-to-use files are in [examples/](examples/); see [examples/README.md](examples/README.md)).

### Binary, PATH, and headless Linux

- **Full path in client configs:** MCP clients often do not inherit your shell `PATH`. In every client config (`cline_mcp_settings.json`, Claude Desktop, Cursor, VS Code), either put the **full absolute path** to the binary in `"command"`, or make sure the binary's directory is on the `PATH` the client sees. A bare `"command": "jackedin"` fails when the binary is not on that `PATH`, which is normal after unpacking a portable archive.
- **Headless Linux:** on a headless Linux system without WebKit/GTK desktop libraries, the main `jackedin` binary cannot start (it fails to load `libwebkit2gtk-4.1.so.0`). Use `jackedin-cli` instead: run `jackedin-cli eula accept`, and set `"command"` to the full absolute path of `jackedin-cli` with `"args": ["mcp"]`.
- **Windows:** point `"command"` at the full path of `jackedin.com` (the console wrapper), not `jackedin.exe`.
- **Linux portable archives (`.tar.gz`):** the extracted `jackedin` / `jackedin-cli` is not on `PATH`, so use its full absolute path.

### Claude Desktop (`claude_desktop_config.json`) & Cursor (`.cursor/mcp.json` / `~/.cursor/mcp.json`)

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

### Cline (`cline_mcp_settings.json`)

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

Do not commit or share a config file containing your real `JACKEDIN_API_TOKEN`.

### MCP bundles (.mcpb)

For MCP clients and registries that install MCP Bundle (`.mcpb`) packages, JackedIN 1.5.0 is also published as one bundle per platform on the [v1.5.0 release](https://github.com/pathprobe-dev/jackedin-mcp/releases/tag/v1.5.0). Each bundle holds a `manifest.json`, the unmodified JackedIN 1.5.0 console binary for that platform (`jackedin.com` on Windows, `jackedin-cli` on Linux), and its `jackedin.integrity` file, which must stay next to the binary. No source code is included. Accept the EULA once (`jackedin.com eula accept` or `jackedin-cli eula accept`) before the first MCP tool call.

- Windows 10/11 x64: https://github.com/pathprobe-dev/jackedin-mcp/releases/download/v1.5.0/jackedin-mcp-1.5.0-windows-amd64.mcpb (SHA-256 `5ceb66d3ac3b5bbb3ad5becf3bcd82c494fbc8a057b33563c147f157ac333840`)
- Linux x86_64: https://github.com/pathprobe-dev/jackedin-mcp/releases/download/v1.5.0/jackedin-mcp-1.5.0-linux-amd64.mcpb (SHA-256 `4358aaa98845845f0f30db462bf8dffe6adb1435c84b25e127b559984b2cfdc7`)
- Linux arm64 / Raspberry Pi OS 64-bit: https://github.com/pathprobe-dev/jackedin-mcp/releases/download/v1.5.0/jackedin-mcp-1.5.0-linux-arm64.mcpb (SHA-256 `4b6250e0ccc1ed357e0e69d01f4b2f699acd15c85f84e349628fd390f98b882c`)

## MCP Tools (Core 12)

`jackedin mcp` exposes 12 core tools documented in `mcp.json`. Tools marked **Requires `automationApi`** need the automation API toggle enabled in Settings; the others work with the local API token alone.

### 1. `list_sessions`
- **What it does:** Lists all currently open JackedIN sessions.
- **When to use:** First step before running commands—check if a session to your target device is already open so you can reuse its `id`.
- **When NOT to use:** Do not poll in a tight loop to wait for device output; use `exec` or `wait_for_output`.
- **Return fields:** Array of session objects: `id`, `title`, `host`, `port`, `protocol`, `logPath`.
- **Example:** `{}`

### 2. `open_session`
- **What it does:** Opens a new SSH, Telnet, or serial console session. Pass `credential` as a named reference (`JACKEDIN_CRED_NAME`, keychain, or `op://` / `bw://` / `vault://` / `keychain://`); raw passwords are refused.
- **When to use:** When no open session exists for the target device.
- **When NOT to use:** When `list_sessions` already shows an open session for that device, or when you only have a raw plaintext password (store it as a named credential first).
- **Return fields:** `id`, `title`, `protocol`, `host`, `port`, `logPath`, `logEnabled`, `notice`, `legacyDevice`, `crypto` (negotiated SSH algorithms, including post-quantum key exchange).
- **Example:** `{"protocol": "ssh", "host": "192.0.2.10", "port": 22, "username": "netops", "credential": "lab-router1"}`

### 3. `exec` (preferred for commands)
- **What it does:** Runs read-only commands on an open session (pass `id` from `open_session` or `list_sessions`), waits for the device prompt after each command, pages through `--More--`, and returns structured JSON. Commands outside the read-only allowlist return `approval_required` and are not sent.
- **When to use:** Default tool for running `show`, `display`, `get`, diagnostic, and verification commands where you need complete output and structured pass/fail results.
- **When NOT to use:** Not for config-changing commands (`configure`, `commit`, `write`, `copy`, `reload`)—use `configure` or `safe_paste` (which prompt a human for approval) instead. Does not open a new connection.
- **Return fields:** `ok`, `prompt`, `commands` (array of `{command, ok, output, prompt, matched_error, timed_out, duration_ms}`), `verify` (`{command, ok, output, prompt, expect_match, expect_no_match, matched, timed_out, matched_error, duration_ms}`).
- **Example:** `{"id": "sess-1", "commands": ["show version", "show ip interface brief"], "timeoutMs": 8000}`

### 4. `send_session`
- **What it does:** Sends raw text to an open session with optional pacing (`lineDelayMs`, `charDelayMs`, `waitForEcho`). Show-type commands run immediately; commands that change the device wait for human approval.
- **When to use:** Interactive prompts or menus that do not follow a standard CLI prompt cycle (e.g., answering a confirmation prompt or navigating a boot menu).
- **When NOT to use:** Avoid for ordinary CLI commands where you need to know the command finished and capture complete output—use `exec` instead.
- **Return fields:** `ok`.
- **Example:** `{"id": "sess-1", "data": "show clock\n", "lineDelayMs": 50}`

### 5. `send_break`
- **What it does:** Sends a serial BREAK (default 300 ms, range 250–5000 ms), Telnet IAC BRK, or SSH RFC 4335 break on an open session. Always requires human approval because a break can interrupt device boot.
- **When to use:** Password recovery, ROMMON/boot-loader interruption, or unsticking a serial console when authorized and a human is present to approve.
- **When NOT to use:** Routine troubleshooting or normal command cancellation (never use unattended).
- **Return fields:** `ok`.
- **Example:** `{"id": "sess-1", "durationMs": 300}`

### 6. `read_session`
- **What it does:** Reads the text currently buffered for an open session without sending anything.
- **When to use:** Inspecting existing terminal output, banners, or output produced after `send_session`.
- **When NOT to use:** Do not use as a substitute for `exec` when running commands that require prompt detection and pager handling.
- **Return fields:** `id`, `output`.
- **Example:** `{"id": "sess-1"}`

### 7. `close_session`
- **What it does:** Closes an open session cleanly by `id`.
- **When to use:** After finishing work on a device so console lines and VTY sessions are freed.
- **When NOT to use:** If a human or subsequent step still needs the active session open.
- **Return fields:** `ok`.
- **Example:** `{"id": "sess-1"}`

### 8. `wait_for_output` *(requires `automationApi`)*
- **What it does:** Waits until an open session's output matches a regex/text `pattern` or `timeoutMs` expires.
- **When to use:** Waiting for a reboot banner, login prompt, or asynchronous syslog/status line after an action.
- **When NOT to use:** When running standard CLI commands—use `exec` instead.
- **Return fields:** `output`, `matched`.
- **Example:** `{"id": "sess-1", "pattern": "login:|router1#", "timeoutMs": 30000}`

### 9. `scan_ports` *(requires `automationApi`)*
- **What it does:** Runs a local TCP connect scan against `host` (optionally choosing `ports`, `sourceIp`, `timeoutMs`, `concurrency`). **Only scan devices you are authorized to test.**
- **When to use:** Checking whether management ports (e.g., 22, 23, 443) are reachable on an authorized lab or network device before opening a session.
- **When NOT to use:** Never run against third-party or unauthorized hosts.
- **Return fields:** `rows`, `savedPath`.
- **Example:** `{"host": "192.0.2.10", "ports": "22,23,443", "timeoutMs": 2000}`

### 10. `ping_host` *(requires `automationApi`)*
- **What it does:** Pings a target host from the local machine.
- **When to use:** Quick Layer-3 reachability check before SSH/Telnet or after a routing change.
- **When NOT to use:** When ICMP is blocked by policy and you need TCP port reachability—use `scan_ports` or `trace_host` with a TCP port.
- **Return fields:** `host`, `reachable`, `transmitted`, `received`, `avgMs`, `summary`.
- **Example:** `{"host": "192.0.2.10"}`

### 11. `trace_host` *(requires `automationApi`)*
- **What it does:** Runs a traceroute to `host`, or falls back to a single TCP check when traceroute cannot run. Supports optional `port` and `sourceIp`.
- **When to use:** Locating where packets drop along a path to an authorized device.
- **When NOT to use:** Simple up/down reachability checks—use `ping_host`.
- **Return fields:** `host`, `sourceIp`, `method`, `summary`, `savedPath`, `hops`.
- **Example:** `{"host": "192.0.2.10", "port": 22}`

### 12. `read_events` *(requires `automationApi`)*
- **What it does:** Reads events from JackedIN's local API event stream.
- **When to use:** Monitoring session lifecycle events, connection state changes, or API notifications.
- **When NOT to use:** Reading terminal command output—use `exec` or `read_session`.
- **Return fields:** Streamed event entries from `/v1/events`.
- **Example:** `{}`

### Additional tools in v1.5.0 `tools/list`

JackedIN 1.5.0 also exposes 5 specialized workflow tools alongside the 12 core tools above:

- **`show`** — Run one allowlisted `show` or `display` command on an open session (auto-allowable; returns `ExecReport`).
- **`get`** — Run one allowlisted `get`, `file show`, or `file list` command on an open session (auto-allowable; returns `ExecReport`).
- **`status`** — Read text already buffered for an open session without sending anything (auto-allowable; returns `{id, output}`).
- **`configure`** — Run config-changing commands on an open session. Every command requires human approval; no argument grants approval (returns `ExecReport`).
- **`safe_paste`** — Paste a configuration block one line at a time, waiting for echo and prompt and pausing on CLI errors. Supports `action` (`start`, `status`, `resume`, `skip`, `abort`) and `dryRun`. Changes require human approval (returns `SafePasteReport`: `ok`, `status`, `total`, `applied`, `skipped`, `remaining`, `sent`, `line`, `text`, `reason`, `pattern`, `output`, `message`, `lines`).

## Security & Human Approval Model

- **Local only:** `jackedin mcp` talks strictly to `127.0.0.1`. The local API is **off by default** and requires a Bearer token. Do not expose it on a network.
- **Approval scope (important):** Human approval gates write and config-changing commands **only in MCP and local API sessions**. When an MCP or local API call attempts a change, JackedIN waits for a person to approve it in the app window (or by typing `allow` on the `jackedin headless` terminal). Denial or 60 seconds with no answer cancels the command. The agent can never approve itself—there is no MCP tool, flag, or API field that grants approval.
- **CLI scope:** `jackedin exec` and `jackedin plink` invoked directly from a shell are **not** gated by the human approval prompt; keep shell execution behind your agent's own command-approval rules.
- **No plaintext secrets in MCP calls:** `open_session` refuses raw passwords; use named credentials or secret-manager references.
- **Authorized devices only:** Only connect to or scan devices you own or are authorized to manage.

## Commercial Disclosure & Licensing

JackedIN is **commercial, closed-source software** made by PathProbe.

- **Free trial:** 72-hour full trial with every feature unlocked. No credit card and no sign-up required.
- **Paid license:** **$19 USD one-time** (launch price; 1 license = 1 computer). No subscription.
- **Buy:** https://getpathprobe.com/jackedin/#pricing (a person completes payment on Paddle; agents cannot purchase autonomously).
- **Activate:** `jackedin license activate '<key>'` or paste the key into the app.
- **Refund policy:** All sales are final, no refunds except where required by law (test during the 72-hour trial first). See https://getpathprobe.com/refund.html.
- **Support:** service@getpathprobe.com
