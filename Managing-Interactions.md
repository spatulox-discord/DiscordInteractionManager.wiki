# Managing Interactions

`Manage Interactions` has two managers with the same menus:
- **Command Manager**: slash commands (type `1`), files in `commands/`
- **ContextMenu Manager**: user and message context menus (types `2` and `3`), files in `context_menu/`

Each manager only sees its own interaction types, on Discord and in the files. It first asks for a **scope**:

```
1. Global commands     global interactions only
2. Guild commands      asks for a guild once, then every action only applies to that guild
3. Back
```

| Action | Global | Guild |
|---|---|---|
| List deployed | yes | yes (interactions specific to the guild) |
| List all available (global + guild) | | yes |
| List local files | yes (global files) | yes (files targeting the guild) |
| Deploy local | yes | yes (only to the chosen guild) |
| Add a guild interaction to the guild | | yes (guild files that do not target the guild yet) |
| Update | yes | yes (only in the chosen guild) |
| Delete | yes | yes (only from the chosen guild) |
| Save deployed interactions into files | yes, `generated_<folder>/` | yes, `generated_<folder>/<guildId>/` |
| Count interactions per guild | | yes |
| Change guild | | yes |

What each action touches:

| Action | Reads | Changes on Discord | Changes in the files |
|---|---|---|---|
| List | Discord, or the local files | nothing | nothing |
| Deploy local | local files not deployed yet | creates the interactions | writes the new IDs |
| Add to this guild | guild files not deployed in the guild | creates the interactions in the guild | adds the guild and its ID |
| Update | local files already deployed | edits the interactions | rewrites the files with the result |
| Delete | Discord | deletes the interactions | removes the deleted IDs |
| Save | Discord | nothing | writes files in `generated_*` |

<details>
<summary>2.0.7 and older</summary>

There was no Global / Guild choice. Each manager had a `List` sub menu (global, specific to a guild, global + guild, count per guild, save global), then `Deploy local`, `Update remote` and `Delete remote`. Update and delete asked `y=global/n=specific` and then a guild for "specific".

- Deploy sent every local file not fully deployed: global files, and guild files to **all** their pending guilds at once.
- Update in "global" mode also updated guild files, in **every** guild where they were deployed.
- Only global interactions could be saved into files.
</details>

## Global menu

Only global interactions (`"command_scope": "global"`). Guild files never appear here.

| Menu | What it does |
|---|---|
| List deployed ... | The global interactions on Discord. |
| List local ... files | The global files, deployed or not. |
| Deploy local | Lists the global files **without** `id`, then creates the selected ones. See [Deploy](#deploy). |
| Update | Shows the global interactions on Discord, then the global files **with** an `id`, and updates the selected ones. See [Update](#update). |
| Delete | Lists the global interactions on Discord and deletes the selected ones. See [Delete](#delete). |
| Save deployed ... into local files | See [Save](#save-deployed-interactions-into-local-files). |

## Guild menu

Choosing `Guild` asks for a guild (see [[CLI Navigation|CLI-Navigation#selecting-a-guild]]). The menu title shows it: `CommandManager - Guild "My server" (123456789012345678)`. Every action then only applies to that guild. If you do not choose a guild, you stay in the scope menu.

| Menu | What it does |
|---|---|
| List ... deployed in this guild | The interactions registered only in this guild. |
| List all ... available in this guild (global + guild) | Two tables, global interactions and interactions specific to this guild: everything members of the guild can see. |
| List local ... files for this guild | The guild files that have this guild in their `id`, deployed or not. |
| Deploy local to this guild | Lists the guild files where this guild is `null`, then creates the selected ones **in this guild only**. |
| Add a guild ... to this guild | Lists the guild files **not deployed in this guild**, even if they do not target it, then creates the selected ones in this guild and adds it to their `id`. See [below](#adding-a-guild-interaction-to-another-guild). |
| Update in this guild | Shows the guild interactions on Discord, then the guild files with an ID for this guild, and updates the selected ones **in this guild only**. |
| Delete from this guild | Lists the guild interactions of this guild on Discord and deletes the selected ones. |
| Save this guild's ... into local files | See [Save](#save-deployed-interactions-into-local-files). |
| Count ... per guild | One line per guild the bot is in: number of global interactions, of guild interactions, and total. |
| Change guild | Asks for another guild and stays in the Guild menu. |

### A file for several guilds

A guild file can target several guilds:

```json
"id": {
  "123456789012345678": null,
  "234567890123456789": null
}
```

Deploy it from the Guild menu of **each** guild. Only the chosen guild gets an ID, the other guilds stay `null` (pending) in the file until you deploy them from their own Guild menu. The same goes for update: an update in one guild does not change the other guilds, and their IDs are kept in the file.

### Adding a guild interaction to another guild

To publish a guild interaction in a guild it does not target yet, you do not need to edit the file:

1. Open the Guild menu of the new guild.
2. `Add a guild ... to this guild`: every guild file not deployed in this guild is listed (files that do not list the guild, and files where it is still `null`).
3. Select the interactions. Each one is created in this guild, and the guild is added to the file with its new ID:

```json
"id": {
  "123456789012345678": "1283746501928374999",
  "345678901234567890": "1283746501928375123"
}
```

The other guilds of the file are not touched. If Discord refuses the creation (`⚠️ Guild <id>: ...`), the file is left as it was.

<details>
<summary>2.0.7 and older</summary>

The guild had to be added by hand in the file (`"<guildId>": null`), then deployed.
</details>

## Deploy

1. The files not deployed yet in the scope are listed (global files without `id`, or guild files where the chosen guild is `null`).
2. Select the interactions (see [[selection|CLI-Navigation#selecting-interactions]]).
3. For each interaction:
   - **global**: `POST /applications/{app}/commands`, the returned ID is written in `id`.
   - **guild**: `POST /applications/{app}/guilds/{guild}/commands`, the returned ID is written for that guild in `id`. On failure (`⚠️ Guild <id>: <message>`), the guild stays `null` so you can try again.
4. `<n>/<total> deployed` is printed.

If `default_member_permissions_string` is set, the file's `default_member_permissions` is updated to match what was sent.

> Discord treats a creation with the **name of an existing interaction** (same type, same scope) as an update of that interaction. Deploying a file whose name is already used on Discord therefore overwrites the existing interaction and links the file to it.

<details>
<summary>2.0.7 and older</summary>

- The whole file content was sent, including `command_scope` and `id`.
- Before 2.0.6, guild commands already deployed in every guild were still listed.
- Before 2.0.0 guild commands used a `guild_ids` list (see [[Interaction Files|Interaction-Files#old-file-formats]]). 1.1.0 added deploying to several guilds with one ID per guild.
- Before 1.0.21 the CLI checked the existing commands before deploying, instead of relying on Discord's upsert.
</details>

## Update

Edit the file first, then run the update. The interactions deployed on Discord are shown first (`ACTUAL DEPLOYED ...`), then the local files you can update (`ACTUAL LOCAL ...`).

What is sent (`PATCH`, globally or in the chosen guild):
- only the [[fields known by Discord|Interaction-Files#fields-sent-to-discord]],
- the permissions computed from the file ([[rules|Scopes-and-Permissions#permissions]]), `null` meaning everyone,
- a reset value for the fields **removed from the file**, because Discord's PATCH only changes the fields it receives: `name_localizations: null`, `nsfw: false`, `contexts: null`, and for slash commands `description_localizations: null`, `options: []`.

After a successful update, the file is rewritten with what was sent. Its IDs are kept, including the IDs of the other guilds for a guild file. Your own extra fields stay in the file.

The interaction is found by its **ID**, so you can rename it by changing `name` and updating. You cannot change its type or its scope with an update, see [[Scopes and Permissions|Scopes-and-Permissions#changing-the-scope]].

<details>
<summary>2.0.7 and older</summary>

- Fields removed from a file (options, `nsfw`, `contexts`, localizations, permissions) stayed on Discord, since they were not sent.
- A guild update without a selected guild fell back to a global update, and one failing guild aborted the update for every guild.
- The update stopped at the first interaction without a readable local file.
- Administrators only commands became public, see [[Scopes and Permissions|Scopes-and-Permissions#administrators-only]].
- 1.1.0 limited the update to deployed interactions (told apart by their ID). Before, update and delete could pick the interactions from the local files or from Discord (since 1.0.3).
- 1.0.17 and older: guild commands were updated with the global route (fixed in 1.0.18).
</details>

## Delete

1. The interactions on Discord are listed (global ones, or the ones of the chosen guild).
2. Select the interactions. Each one is deleted: `<name> deleted globally` or `<name> deleted in guild <guild name>`.
3. Then every local file of the manager folder is checked for the deleted IDs:
   - global file: `id` is removed,
   - guild file: the guild is set back to `null`.

Only successful deletions are cleaned from the files. The list comes from Discord, so you can also delete interactions that have no local file.

After deleting a guild interaction, its guild stays in the file with `null`: the next Deploy in that guild creates it again. Remove the guild key from `id` if you do not want it there anymore.

<details>
<summary>2.0.7 and older</summary>

- A failed deletion still removed the ID from the local file.
- Global deletions printed `deleted for undefined`.
- 1.0.17 and older: guild commands could not be deleted, and commands could be deleted twice (fixed in 1.0.18).
</details>

## Save deployed interactions into local files

Fetches the interactions from Discord and writes each one in the [[local file format|Interaction-Files]]:
- Global menu: global interactions, into `generated_commands/` (or `generated_context_menu/`).
- Guild menu: interactions of the chosen guild, into `generated_commands/<guildId>/`, so they never overwrite the global ones.

With `_dev` folders in [[dev mode|Dev-Mode]]. Example of a saved global interaction:

```json
{
  "type": 1,
  "name": "ping",
  "description": "Check the bot latency",
  "default_member_permissions": null,
  "dm_permission": true,
  "default_permission": true,
  "integration_types": [0],
  "contexts": [0, 1, 2],
  "nsfw": false,
  "default_member_permissions_string": [],
  "command_scope": "global",
  "id": "1283746501928374650"
}
```

The Discord fields are the ones returned by Discord, the last three are added by the CLI. A saved guild interaction has `"command_scope": "guild"` and `"id": { "<guildId>": "<commandId>" }`.

- The file name is the interaction name. Characters that are not allowed in file names (`/ \ : * ? " < > |`) are replaced by `_`.
- When two interactions have the same name (a user and a message context menu can), the second one gets its type as suffix: `Report_3.json`.
- An existing file with the same name is overwritten.
- The CLI never reads the `generated_*` folders. To manage these interactions with the CLI (for example interactions created by another tool), move the files into `commands/` or `context_menu/`: they already contain the Discord ID, so update and delete work on them right away.

<details>
<summary>2.0.7 and older</summary>

- Only global interactions could be saved.
- The raw name was used as file name: a `/` in the name broke the path, and a user and a message context menu with the same name overwrote each other.
- The options, the `nsfw` flag and the localizations of slash commands were not saved.
- Count per guild printed one header per guild.
- 1.0.21 added this action. 1.1.0 added the global + guild listing and the separate "Count" action.
</details>

Next: [[Scopes and Permissions|Scopes-and-Permissions]]
