# Installation and Configuration

## Requirements

- **Node.js 18.17 or newer** (required by `undici`, which `@discordjs/rest` uses to send the requests).
- A Discord bot token. The bot does not need to be online: the CLI only calls the Discord REST API.

<details>
<summary>2.2.0 and older</summary>

The package declared Node 18, but needs 18.17 like `undici`.
</details>

## Install

```bash
npm install @spatulox/discord-interaction-manager
```

The package installs a `dim` command (for "Discord Interaction Manager"). Its runtime dependencies are `@discordjs/rest`, `discord-api-types` and `dotenv`. You do not need `discord.js`.

<details>
<summary>2.0.7 and older</summary>

- 2.0.7: `discord.js` was a **peer dependency**, you had to install it yourself.
- 2.0.6 and older: `discord.js` was a regular dependency, installed with the package.
- The CLI used `@discordjs/rest` and `discord-api-types` without declaring them, they were only present through `discord.js`. This broke with pnpm and Yarn PnP.
</details>

## Run

In a standard terminal or the VS Code terminal:

```bash
npx dim
```

In the WebStorm terminal, `dim` alone works too:

```bash
dim
```

Run it from the root of your project: the default interaction folder (`./handlers`) is relative to the current directory.

At startup the CLI:
1. Reads `DISCORD_BOT_TOKEN`. If it is missing, it prints the error and exits.
2. Calls `GET /applications/@me` with the token to get the **application ID** and the **bot name**. If the call fails (invalid token, no network), it prints `Cannot connect to Discord, check DISCORD_BOT_TOKEN and your connection (...)` and exits.
3. Shows the main menu, with `Connected as "<bot name>"`.

## Environment variables

The variables are read from the environment, or from a `.env` file in the current directory (loaded automatically with dotenv).

```env
DISCORD_BOT_TOKEN=example
# Optional: folder where the interaction files are stored (default: ./handlers)
DISCORD_INTERACTION_FOLDER=./handlers
# Optional: "true" uses the *_dev folders (commands_dev, context_menu_dev)
DISCORD_BOT_DEV=false
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `DISCORD_BOT_TOKEN` | yes | | Token of the bot. The application ID is read from Discord with it. |
| `DISCORD_INTERACTION_FOLDER` | no | `./handlers` | Folder where the interaction files are read and written. Relative or absolute path. |
| `DISCORD_BOT_DEV` | no | off | `true` or `1` (case insensitive) enables the [[dev mode|Dev-Mode]]. Any other value, including `false`, keeps it off. |

<details>
<summary>2.0.7 and older: DISCORD_BOT_CLIENTID</summary>

`DISCORD_BOT_CLIENTID` was **required**: it had to contain the application ID of the bot (a Discord ID). The CLI stopped with `Missing environment variable : DISCORD_BOT_CLIENTID` when it was missing.

The ID check rejected IDs of 17, 18 or 20 digits, so bots with an 18 digit ID could not start.

Since 2.1.0 the variable is ignored and can be removed from your `.env`: the ID is fetched from Discord with the token.
</details>

<details>
<summary>2.0.7 and older: DISCORD_BOT_DEV</summary>

- 1.0.16 to 2.0.7: the variable was optional, but **any value** enabled the dev mode, including `false`.
- 1.0.15: the variable was required.
- Before 1.0.15: the dev mode did not exist.
</details>

<details>
<summary>2.0.7 and older: other startup changes</summary>

- A missing variable or an invalid token printed a stack trace, or the CLI kept running as "Unknown Bot".
- `DISCORD_INTERACTION_FOLDER` exists since 1.0.3. An absolute path could not be created (`ENOENT`).
- dotenv printed an advertising tip on every run.
- 1.0.13: dotenv was removed, the variables had to be set in the environment. It is back since 1.0.14.
</details>

## Folder layout

With the default configuration:

```
handlers/
├── commands/                  slash commands (type 1)
├── context_menu/              context menus (types 2 and 3)
├── generated_commands/        slash commands saved from Discord
│   └── <guildId>/             guild slash commands saved from that guild
└── generated_context_menu/    context menus saved from Discord
    └── <guildId>/
```

- With `DISCORD_BOT_DEV=true`, every folder gets a `_dev` suffix: `commands_dev/`, `context_menu_dev/`, `generated_commands_dev/`, `generated_context_menu_dev/`.
- Folders are created when a file is first written in them.
- Files whose name starts with `example` (any case) are never read, see [[Interaction Files|Interaction-Files#ignored-files]].
- The `generated_*` folders are only written by the "Save ... into local files" actions. The CLI never reads them. See [[Managing Interactions|Managing-Interactions#save-deployed-interactions-into-local-files]].

Next: [[CLI Navigation|CLI-Navigation]]
