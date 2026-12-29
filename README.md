# Straiker MCP server

Connect Claude, Cursor and any other MCP client to your [Straiker](https://straiker.ai) tenant: reports on your AI estate with a fix on every row, and the Straiker Console's actions from the chat. Every change is shown to you and sent only after you approve it.

You run the server yourself. It talks only to the Straiker API, with your own Straiker key, and it starts read-only.

**The source lives in a private repository.** This repository publishes the release files.

**Quickstart.** One page to install it and start using it: [docs/straiker-mcp-quickstart.pdf](docs/straiker-mcp-quickstart.pdf).

## Download

Get the files from the [latest release](https://github.com/straiker-ai/straiker-mcp-dist/releases/latest).

| File | For |
|---|---|
| [`straiker.mcpb`](https://github.com/straiker-ai/straiker-mcp-dist/releases/latest/download/straiker.mcpb) | Claude Desktop, as a desktop extension |
| [`straiker-mcp.tgz`](https://github.com/straiker-ai/straiker-mcp-dist/releases/latest/download/straiker-mcp.tgz) | Cursor, Claude Code and any other MCP client; a team server |
| `straiker-claude-plugin-<version>.zip` | Claude Code, as a plugin |
| `SHA256SUMS` | Checksums of the versioned files |
| `sbom-<version>.cdx.json` | Software bill of materials (CycloneDX) |

These links always give the newest release. Each release also carries the same files with its version in the name.

Check a download before you install it:

```bash
shasum -a 256 -c --ignore-missing SHA256SUMS    # macOS
sha256sum -c --ignore-missing SHA256SUMS        # Linux
```

## Before you start

- A Straiker key: in the Straiker Console, **Settings > API Keys** ([how to create one](https://docs.straiker.ai/administration/api-keys)). What the key may do limits what the server can do.
- Node.js 20.18.1 or later, for everything except the Claude Desktop extension.

## Install

### Claude Desktop

Download [`straiker.mcpb`](https://github.com/straiker-ai/straiker-mcp-dist/releases/latest/download/straiker.mcpb) and double-click it. Paste your Straiker key, then pick the access level (`read` unless you change it) and the theme.

### Cursor

```bash
npm install -g https://github.com/straiker-ai/straiker-mcp-dist/releases/latest/download/straiker-mcp.tgz
mkdir -p ~/.straiker-mcp && chmod 700 ~/.straiker-mcp
printf '%s' "$STRAIKER_API_KEY" > ~/.straiker-mcp/key && chmod 600 ~/.straiker-mcp/key
```

Add the server to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project). Cursor starts it within seconds.

```json
{
  "mcpServers": {
    "straiker": {
      "command": "straiker-mcp",
      "env": {
        "STRAIKER_API_KEY_FILE": "${userHome}/.straiker-mcp/key",
        "STRAIKER_MCP_ACCESS": "act"
      }
    }
  }
}
```

- **Theme.** The report page follows Cursor's theme.
- **Windows.** The commands and the `${userHome}` path are for macOS and Linux. On Windows, give the key file's full path as `STRAIKER_API_KEY_FILE`.
- **Changes.** To make changes from Cursor, run the server this way, on your own computer.

### Claude Code

```bash
npm install -g https://github.com/straiker-ai/straiker-mcp-dist/releases/latest/download/straiker-mcp.tgz
export STRAIKER_API_KEY=...   # from your secret manager
claude mcp add straiker \
  --env STRAIKER_API_KEY="$STRAIKER_API_KEY" \
  --env STRAIKER_MCP_ACCESS=act \
  -- straiker-mcp
```

### Codex

Checked with Codex CLI 0.157.1. Reports are shown as text. Install the package and write the key file as for Cursor, then:

```bash
codex mcp add straiker --env STRAIKER_API_KEY_FILE="$HOME/.straiker-mcp/key" --env STRAIKER_MCP_ACCESS=act -- straiker-mcp
```

### OpenCode

Checked with OpenCode 1.17.11. Reports are shown as text. Install the package and write the key file as for Cursor. Add the server to `opencode.json` in a project, or to `~/.config/opencode/opencode.json`, with the key file's full path:

```json
{
  "mcp": {
    "straiker": {
      "type": "local",
      "command": ["straiker-mcp"],
      "enabled": true,
      "environment": { "STRAIKER_API_KEY_FILE": "/Users/you/.straiker-mcp/key" }
    }
  }
}
```

`opencode mcp list` says whether it connected. OpenCode cannot show an approval request, so the server reads and drafts there and refuses a change.

### VS Code (GitHub Copilot)

Written from VS Code 1.151's documentation; not run by us yet. Install the package and write the key file as for Cursor. Add the server to `~/.copilot/mcp-config.json` (every workspace) or `.mcp.json` at the workspace root:

```json
{
  "mcpServers": {
    "straiker": {
      "type": "stdio",
      "command": "straiker-mcp",
      "env": { "STRAIKER_API_KEY_FILE": "${HOME}/.straiker-mcp/key", "STRAIKER_MCP_ACCESS": "act" },
      "tools": ["*"]
    }
  }
}
```

Or run **MCP: Add Server**, choose **Command (stdio)** and enter `straiker-mcp`.

### Any other MCP client

Install the command with the same `npm install -g` line, then add it to the client's MCP configuration as the command `straiker-mcp`, with `STRAIKER_API_KEY_FILE` (or `STRAIKER_API_KEY`) and `STRAIKER_MCP_ACCESS` in its environment.

## Updates

Once a day the server asks this repository whether a newer release is out, and tells your assistant, which tells you how to update: run the install line again and restart your app. The request carries no key and nothing about you. `STRAIKER_MCP_UPDATE_CHECK=off` turns it off.

## Check it

```bash
STRAIKER_API_KEY_FILE=~/.straiker-mcp/key straiker-mcp check    # tenant, user, access, tools
straiker-mcp --help                                            # every command and setting
```

## How to use it

Ask in plain words. The assistant picks the tools, and shows you any change before it is made.

| To | Ask |
|---|---|
| See your AI estate | "Show me the State of AI report." |
| See what needs attention | "What needs attention today?" |
| Find shadow AI | "Show me the shadow AI report for the last 7 days." |
| Check your supply chain | "Which MCP servers reach sensitive data?" |
| Check your attack surface | "Which public agents failed red teaming?" |
| Onboard a cloud account | "Onboard my AWS account to Straiker." |
| Onboard a gateway | "Connect our LiteLLM gateway to Straiker." |
| Onboard a coding agent | "Connect Claude Code to Straiker." |
| Install the endpoint scanner | "How do I install the endpoint scanner?" |
| Check an integration | "Which integrations never sent traffic?" |
| Build a readout | "Build a State of AI readout as a PDF, with the estate, the top insights and the red-teaming widgets." |

Onboarding needs `STRAIKER_MCP_ACCESS=admin` and a Straiker key with `integration:write`. For the endpoint scanner and the browser extension, the assistant gives the Console download page and the guide.

## Skills

Three skills ship in the package under `skills/`: the steps and rules for one job, written for the assistant. Each uses this server's tools.

| Skill | Job |
|---|---|
| `straiker-pov-readout` | A customer-facing proof-of-value readout: a 5 to 7 page State of AI Report PDF |
| `straiker-red-team-to-guardrail` | Turn the attacks an agent failed into a Defend guardrail, retest, and show the difference |
| `straiker-mcp-supply-chain` | Review MCP servers, skills and tools: scan, decide, allow and deny lists, guardrails |

Claude Code reads skills from `~/.claude/skills/`. After the npm install:

```sh
cp -R "$(npm root -g)/@straiker-ai/mcp/skills/straiker-pov-readout" ~/.claude/skills/
```

## Access levels

What a person can do is the lower of two limits: the server's `STRAIKER_MCP_ACCESS` setting and the permissions on their own Straiker key.

| Level | Adds |
|---|---|
| `read` (default) | Reports, inventory, findings, sessions, exports |
| `draft` | Defend rules, policies and Ascend tests, saved so they do nothing until someone switches them on |
| `act` | Changes that add or record: triage, tags, owners, review status, scans, red-team runs, adding to a policy |
| `admin` | Everything else the Console can do: deny lists, kill switch, blocking, connecting integrations, undo |

Every `act` and `admin` change is shown to you first and sent only after you approve it.

## Security

[SECURITY.md](SECURITY.md) says what the server can do, how keys and secrets are handled, and what it never does. `THIRD_PARTY_LICENSES.txt` inside each package lists the open-source software it includes.

## Help

Contact your Straiker team.
