<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="discord-agent-cli — Agent-first Discord CLI with uniform JSON stdout" src="docs/assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Python](https://img.shields.io/badge/python-3.10%2B-0d1117?style=flat-square&labelColor=0d1117&color=5865f2)](#installation)
[![discord.py](https://img.shields.io/badge/discord.py-2.3%2B-0d1117?style=flat-square&labelColor=0d1117&color=7289da)](requirements.txt)
[![Commands](https://img.shields.io/badge/commands-24-0d1117?style=flat-square&labelColor=0d1117&color=34d399)](#commands)
[![Contract](https://img.shields.io/badge/stdout-strict%20JSON-0d1117?style=flat-square&labelColor=0d1117&color=fbbf24)](#output-contract)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e)](LICENSE)

<p>
  <a href="#output-contract">Output Contract</a> &nbsp;&middot;&nbsp;
  <a href="#installation">Install</a> &nbsp;&middot;&nbsp;
  <a href="#discord-bot-setup">Bot Setup</a> &nbsp;&middot;&nbsp;
  <a href="#commands">Commands (24)</a> &nbsp;&middot;&nbsp;
  <a href="#mock-mode-no-token">Mock Mode</a> &nbsp;&middot;&nbsp;
  <a href="#known-limitations">Limitations</a>
</p>

</div>

---

A **Discord command-line client** designed to be driven by an **AI agent**: every command prints a **single, uniform JSON object to `stdout`** — never free-form text. Internal logs stay strictly on `stderr`, and tokens are never printed (including in error messages).

```mermaid
flowchart LR
    G["guilds"] --> C["channels &lt;guild_id&gt;"]
    C --> M["messages &lt;channel_id&gt;"]
    M --> A["send / react / search"]
    A --> W["watch &lt;channel_id&gt;\n(NDJSON stream)"]
```

## Output Contract

**Success** (exit code `0`):

```json
{"ok": true, "command": "messages", "data": [ ... ]}
```

**Error** (exit code `1`):

```json
{"ok": false, "command": "send", "error": {"type": "Forbidden", "message": "Missing Permissions"}}
```

- **`watch`** emits **NDJSON** (one JSON object per line): `{"ok": true, "event": "message", "data": {...}}`
- **`--pretty`** indents JSON for human reading; omitted by default for compact machine parsing.
- **Internal logs** always write to **`stderr`**, never `stdout`.

## Installation

```bash
git clone https://github.com/wk0t/discord-agent-cli.git
cd discord-agent-cli
pip install -r requirements.txt
```

Dependency: `discord.py>=2.3,<3`.

## Discord Bot Setup

1. Open [discord.com/developers/applications](https://discord.com/developers/applications) &rarr; **New Application** &rarr; **Bot** tab &rarr; **Add Bot**.
2. Copy the bot **token** (*Reset Token*).
3. Enable **privileged intents** under *Bot*:
   - `SERVER MEMBERS INTENT` *(required for `members`)*
   - `MESSAGE CONTENT INTENT` *(required to read message text)*
4. Under **OAuth2 &rarr; URL Generator**, select scope `bot` (plus `applications.commands` if needed) and grant the required permissions (`View Channels`, `Send Messages`, `Read Message History`, `Add Reactions`, `Manage Messages`, `Manage Channels`, `View Server Members`), then invite the bot to your server.

### Token Configuration

```bash
cp .env.example .env                    # set DISCORD_TOKEN inside .env (gitignored)
# or environment variable:
export DISCORD_TOKEN="your_token"
# or per command:
python discord_cli.py --token "your_token" whoami
```

## Commands

All **24 commands** grouped by domain:

### Identity &amp; Servers

| Command | Description | Example |
| :--- | :--- | :--- |
| `whoami` | Bot identity and gateway latency | `python discord_cli.py whoami` |
| `guilds` | List servers the bot belongs to | `python discord_cli.py guilds` |
| `guild <id>` | Server details and roles | `python discord_cli.py guild 111...` |
| `roles <guild_id>` | List server roles | `python discord_cli.py roles 111...` |
| `emojis <guild_id>` | List custom server emojis | `python discord_cli.py emojis 111...` |

### Channels &amp; Threads

| Command | Description | Example |
| :--- | :--- | :--- |
| `channels <guild_id>` | List channels (`--type`, `--category`) | `python discord_cli.py channels 111... --type text` |
| `channel <id>` | Channel details | `python discord_cli.py channel 222...` |
| `create-channel <guild_id> <name>` | Create a channel (`--type`, `--category`, `--topic`) | `python discord_cli.py create-channel 111... "announcements" --type text` |
| `delete-channel <id>` | Delete a channel | `python discord_cli.py delete-channel 222...` |
| `threads <channel_id> [--archived]` | List active or archived threads | `python discord_cli.py threads 222...` |
| `create-thread <channel_id> <name>` | Create a thread (`--message-id`, `--private`) | `python discord_cli.py create-thread 222... "thread-1"` |

### Messages, Reactions &amp; Search

| Command | Description | Example |
| :--- | :--- | :--- |
| `messages <channel_id>` | Message history (`-n`, `--before`, `--after`) | `python discord_cli.py messages 222... -n 30` |
| `send <channel_id> <text>` | Send message (`--reply-to`, `--file`, `--embed-*`) | `python discord_cli.py send 222... "Hi!"` |
| `edit <channel_id> <msg_id> <text>` | Edit a message written by the bot | `python discord_cli.py edit 222... 333... "corrected"` |
| `delete <channel_id> <msg_id>` | Delete a message | `python discord_cli.py delete 222... 333...` |
| `react <channel_id> <msg_id> <emoji>` | Add a reaction to a message | `python discord_cli.py react 222... 333... "👍"` |
| `unreact <channel_id> <msg_id> <emoji>` | Remove a reaction from a message | `python discord_cli.py unreact 222... 333... "👍"` |
| `pins <channel_id>` | List pinned messages | `python discord_cli.py pins 222...` |
| `search <query> --channel/--guild <id>` | Search message history (`--max`, default `2000`) | `python discord_cli.py search "meeting" --guild 111... --max 5000` |

### Users, Members &amp; Real-Time

| Command | Description | Example |
| :--- | :--- | :--- |
| `members <guild_id> [-n]` | List server members | `python discord_cli.py members 111... -n 200` |
| `member <guild_id> <user_id>` | Member details inside a server | `python discord_cli.py member 111... 999...` |
| `profile <user_id>` | Global profile of a user | `python discord_cli.py profile 999...` |
| `dm <user_id> <text>` | Send a direct message | `python discord_cli.py dm 999... "hello in DM"` |
| `watch <channel_id...>` | Stream new messages as NDJSON (`--timeout N` or `Ctrl-C`) | `python discord_cli.py watch 222... 444... --timeout 60` |

## Mock Mode (no token)

Verify your agent's JSON parser offline without a Discord account or network access:

```bash
python discord_cli.py --mock --pretty guilds
python discord_cli.py --mock messages 123 -n 5
python discord_cli.py --mock watch 123
```

### Example Agent Workflow

```bash
python discord_cli.py guilds                           # 1. pick a server
python discord_cli.py channels <guild_id>              # 2. locate #general
python discord_cli.py messages <channel_id> -n 50      # 3. read recent context
python discord_cli.py send <channel_id> "Summary: ..." # 4. reply
python discord_cli.py watch <channel_id> --timeout 300 # 5. stream follow-ups
```

## Known Limitations

- `search --guild` walks history channel by channel — always bound it with `--max` (default `2000` messages scanned).
- `edit` only works on messages authored by the bot itself (Discord API rule).
- `members` requires the **Server Members** privileged intent in the Discord Developer Portal.
- The bot token is never emitted to `stdout` or `stderr`, including inside error payloads.

## License

[MIT](LICENSE).
