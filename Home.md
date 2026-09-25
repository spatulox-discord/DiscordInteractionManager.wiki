# Discord Interaction Manager

**Discord Interaction Manager** (`dim`) is an interactive terminal tool, with a local web UI, to generate, deploy, list, update and delete the interactions of a Discord bot: slash commands and context menus, globally or for specific guilds.

Your interactions live as JSON files in your project. The CLI keeps them in sync with Discord and writes the Discord IDs back into the files, so you always know what is deployed, where, and with which permissions.

> This wiki documents version **2.4.0**. When a behavior changed, the previous behavior is described in a collapsible block named after the versions it applies to, such as "2.0.7 and older".

## Supported interactions

| Type | Discord name | Folder |
|---|---|---|
| `1` | Slash command (`CHAT_INPUT`) | `commands/` |
| `2` | User context menu | `context_menu/` |
| `3` | Message context menu | `context_menu/` |

Not supported:
- **Message components** (buttons, select menus, modals): they are not registered on Discord, your bot sends them at runtime.
- **Activities**: they are a complete game feature, not a static interaction.

## Pages

1. [[Installation and Configuration|Installation-and-Configuration]]: install, run, environment variables, folder layout
2. [[CLI Navigation|CLI-Navigation]]: menus, how to select interactions and guilds
3. [[Web UI|Web-UI]]: the same actions from a local web page, and a visual builder for the files
4. [[Interaction Files|Interaction-Files]]: the JSON format of the local files
5. [[Generating Interactions|Generating-Interactions]]: the slash command and context menu generators
6. [[Managing Interactions|Managing-Interactions]]: list, deploy, update, delete
7. [[Scopes and Permissions|Scopes-and-Permissions]]: global vs guild interactions, permissions
8. [[Dev Mode|Dev-Mode]]: keep a dev bot and a prod bot apart
9. [[Troubleshooting]]: error messages and what to do
10. [[Contributing]]: work on the code of the CLI
11. [[Changelog]]

## Quick start

```bash
npm install @spatulox/discord-interaction-manager
echo 'DISCORD_BOT_TOKEN=your-bot-token' > .env
npx dim
```

Then:
1. `Generate Files` to create a slash command or a context menu file.
2. `Manage Interactions` > `Command Manager` (or `ContextMenu Manager`) > `Global` (or `Guild` and a guild) > `Deploy local` to send it to Discord.
3. Edit the file, then `Update` in the same menu to apply your changes.

Prefer clicking? `npx dim web` opens the same actions in your browser, with a visual builder for the files: see [[Web UI|Web-UI]].

## Discord documentation

This wiki assumes you know how Discord interactions work. If not, see:
- [Interactions overview](https://docs.discord.com/developers/interactions/overview)
- [Receiving and responding](https://docs.discord.com/developers/interactions/receiving-and-responding)
- [Application commands](https://docs.discord.com/developers/interactions/application-commands): [slash commands](https://docs.discord.com/developers/interactions/application-commands#slash-commands), [user commands](https://docs.discord.com/developers/interactions/application-commands#user-commands), [message commands](https://docs.discord.com/developers/interactions/application-commands#message-commands)
