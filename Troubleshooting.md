# Troubleshooting

## At startup

**`❌ Missing environment variable : DISCORD_BOT_TOKEN`**
The token is not set. Add it to a `.env` file in the folder where you run `dim`, or export it in your shell. See [[Installation and Configuration|Installation-and-Configuration]].

**`❌ Cannot connect to Discord, check DISCORD_BOT_TOKEN and your connection (...)`**
The CLI could not read the application with the token. The message in parentheses comes from Discord or from the network. Usually the token is wrong or was regenerated: copy it again from the Bot tab of the Developer Portal.

**`Missing environment variable : DISCORD_BOT_CLIENTID`**
You are running 2.0.7 or older. Set `DISCORD_BOT_CLIENTID` to the application ID, or upgrade to 2.1.0 where it is not needed anymore.

## Files

**`No files found`**
The folder is empty or does not exist. Check `DISCORD_INTERACTION_FOLDER`, `DISCORD_BOT_DEV` (dev mode reads the `_dev` folders), and the folder you run `dim` from. Files whose name starts with `example` are ignored.

**`Failed to read directory ...`**
The interaction folder does not exist yet. Generate a file, or create the folder.

**`Failed to read JSON file <path>: ...`**
The file is not valid JSON (trailing comma, comment, missing quote...).

**`Invalid interaction file <path>: ...`**
The file is valid JSON but not a valid interaction, the message says which field is wrong. See [[Interaction Files|Interaction-Files#validation]].

**`Invalid interaction file <path>: Unknown permission in 'default_member_permissions_string': "<name>"`**
A name in `default_member_permissions_string` is not a Discord permission. Fix the spelling (names are case sensitive), the file is skipped until then. See [[Scopes and Permissions|Scopes-and-Permissions#permissions]].

**`<path>: a ... does not belong in the commands folder`** (or `context_menu folder`)
A context menu is in `commands/`, or a slash command in `context_menu/`. Move the file to the folder of its type, it is skipped until then.

**`Unknow permission in default_member_permissions: <name>`**
You are running 2.2.0 or older: the name is ignored, and if no name is known the interaction is restricted to administrators. Fix the spelling.

## Selection

**`Invalid number`**
The selection contains something that is not an index of the table, or an index out of range. Nothing was done, type the numbers again or press Enter to cancel. See [[CLI Navigation|CLI-Navigation#selecting-interactions]].

**`No commands(s) found` / `No context_menu(s) found`**
Nothing to act on: for Deploy, every file of the scope is already deployed (or no guild file targets the chosen guild); for Update, no file of the scope has an ID; for Delete, nothing is registered on Discord in that scope.

**`No available Guild`**
The bot is in no guild. Invite it first.

**`No guild found. Add it to a guild later ...`** (generators)
The bot is in no guild: the file is saved as a guild interaction with no guild (`"id": {}`). Invite the bot, then use "Add a guild ... to this guild" in the Guild menu.

## Deploy, update, delete

**`[ERROR] Guild <id>: ...` or `[ERROR] Global: ...`** (`⚠️ Guild <id>: ...` or `⚠️  Global: ...` with 2.3.2 and older)
Discord refused the creation. The message comes from Discord (invalid option, name already used, missing access to the guild...). For guild interactions, the failing guild stays `null` and can be deployed again.

**`<name>: No Discord ID, cannot update ...` / `<name>: No Discord ID, cannot delete ...`**
The interaction has no `id`: deploy it first.

**`<name>: No Discord ID for guild <id>, cannot delete ...`**
The interaction is not deployed in the chosen guild, nothing to delete there.

**`<name>: already deleted on Discord, its ID is removed from the local file`**
The interaction was deleted without the CLI (Developer Portal, another tool, your bot). Nothing to do: the file is back to "not deployed" and can be deployed again. See [[Managing Interactions|Managing-Interactions#interactions-already-deleted-on-discord]].

**A file stays deployed but the interaction is not on Discord anymore**
Run Update on it: Discord answers that it no longer exists, and its ID is removed. With 2.3.1 and older, remove the ID from the file by hand.

**`<name>: No command ID for guild <id>`**
The interaction has no ID for the chosen guild: it is not deployed there. Deploy it from that Guild menu first ("Deploy local to this guild", or "Add a guild ... to this guild" if the file does not target the guild).

**`<name>: deployed with the ID <id>, but <file> is missing or no longer global: the ID was not saved`** (or `no longer a guild ...: the new IDs were not saved`)
The file was removed or its `command_scope` changed while you were choosing the interactions. The interaction exists on Discord: put the file back as it was and deploy it again, Discord finds it by its name and the ID is saved.

**`<name>: Local file not found, the file was not updated`**
Discord was updated but the local file could not be read again. Check the file.

**`<name>: The scope differs from the local file, the file was not updated`**
The file changed during the update. Discord was updated, check the file and run the update again.

**`<file> and <file> both define the ... "<name>" globally: Discord keeps only one of them`** (or `in guild <id>`)
Two local files describe the same interaction in the same scope. Deploying both gives them the same ID. Rename one of them or remove the duplicate. See [[Managing Interactions|Managing-Interactions#deploy]].

**An interaction I removed from a file is still on Discord**
Removing a file does not delete anything. Use `Delete` in the Global menu, or `Delete from this guild` in the Guild menu.

**The permission settings of a server were reset**
Server admins set their overrides (Server Settings > Integrations) on an interaction ID. If the interaction was deleted and deployed again, or its scope changed, it has a new ID and the overrides are gone. Use Update to change an interaction. See [[Scopes and Permissions|Scopes-and-Permissions#server-permission-overrides]].

**My deployed interaction does not appear in Discord**
The Discord client can keep an old list of interactions: reload it (Ctrl+R). Then check `contexts`, `integration_types` and the permissions: a member without the required permissions does not see the interaction.

## Web UI

**`No session token: open the URL printed by "dim web" in the terminal`**
The page was opened without its URL (from the address bar, a bookmark, a new tab). Open the URL printed in the terminal, it holds the session token. See [[Web UI|Web-UI#access]].

**`Missing or wrong session token, open the URL printed in the terminal`**
The web UI was started again since the page was opened, with a new token. Open the new URL printed in the terminal.

**`The server does not answer: is "dim web" still running?`**
`dim web` was stopped (Ctrl+C), or the CLI that opened the page was exited. Start it again and open the new URL.

**`--port expects a port number (0-65535)`**
The value after `--port` is not a port number, or is missing.

**`Cannot list the guilds of the bot: ...`** (and `Cannot list the guilds: Refresh to try again` in the guild picker)
Discord did not answer the listing of the guilds. The Global scope still works: click `Refresh` to try again.

**`Cannot be listed: see the log, then Refresh`**
Listing the local files or the interactions on Discord failed. The reason is in the Log panel, then click `Refresh`.

**`<file> is deployed: delete the interaction from Discord first, or its IDs would be lost`**
`Delete file` only deletes files deployed nowhere. Delete the interaction from Discord first (`Delete` in the On Discord list).

**`The scope of a deployed interaction cannot change: delete it from Discord first, then deploy it again`** (or `The type of a deployed interaction cannot change ...`)
The builder cannot turn a deployed interaction into another one. See [[Changing the scope|Scopes-and-Permissions#changing-the-scope]].

**`Deployed in guild <id>: delete it from this guild first`**
A guild the interaction is deployed in was removed from its guilds. Delete it from that guild (Guild scope of the list) before removing the guild.

## Still stuck?

Open an issue: https://github.com/spatulox-discord/DiscordInteractionManager/issues
