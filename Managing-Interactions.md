# Managing Interactions

`Manage Interactions` has two managers with the same menus:
- **Command Manager**: slash commands (type `1`), files in `commands/`
- **ContextMenu Manager**: user and message context menus (types `2` and `3`), files in `context_menu/`

Each manager only sees its own interaction types, on Discord and in the files. It first asks for a **scope**:

```
1. Global commands            global interactions only
2. Guild commands             asks for a guild once, then every action only applies to that guild
3. Commands in all guilds     guild interactions in every guild at once
4. Back
```

| Action | Global | Guild | All guilds |
|---|---|---|---|
| List deployed | yes | yes (interactions specific to the guild) | yes (each guild interaction with its number of guilds and local file) |
| List all available (global + guild) | | yes | |
| List local files | yes (global files) | yes (files targeting the guild) | |
| Deploy local | yes | yes (only to the chosen guild) | |
| Add a guild interaction to the guild | | yes (guild files that do not target the guild yet) | |
| Update | yes | yes (only in the chosen guild) | yes (in every guild it is deployed in) |
| Delete | yes | yes (only from the chosen guild) | yes (from every guild, even without local file) |
| Save deployed interactions into files | yes, `generated_<folder>/` | yes, `generated_<folder>/<guildId>/` | |
| Count interactions per guild | | | yes |
| Change guild | | yes | |

After every List action, you can type numbers of the table to see the [details of these interactions](#interaction-details).

What each action touches:

| Action | Reads | Changes on Discord | Changes in the files |
|---|---|---|---|
| List | Discord, or the local files | nothing | nothing |
| Deploy local | local files not deployed yet | creates the interactions | writes the new IDs |
| Add to this guild | guild files not deployed in the guild | creates the interactions in the guild | adds the guild and its ID |
| Update | local files already deployed | edits the interactions | updates the permission bitfield |
| Delete | Discord | deletes the interactions | removes the deleted IDs, and the IDs of interactions [already deleted](#interactions-already-deleted-on-discord) |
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
| List deployed ... | The global interactions on Discord, then [details](#interaction-details) on demand. |
| List local ... files | The global files, deployed or not, then [details](#interaction-details) on demand. |
| Deploy local | Lists the global files **without** `id`, then creates the selected ones. See [Deploy](#deploy). |
| Update | Shows the global interactions on Discord, then the global files **with** an `id`, and updates the selected ones. See [Update](#update). |
| Delete | Lists the global interactions on Discord and deletes the selected ones. See [Delete](#delete). |
| Save deployed ... into local files | See [Save](#save-deployed-interactions-into-local-files). |

## Guild menu

Choosing `Guild` asks for a guild (see [[CLI Navigation|CLI-Navigation#selecting-a-guild]]). The menu title shows it: `CommandManager - Guild "My server" (123456789012345678)`. Every action then only applies to that guild. If you do not choose a guild, you stay in the scope menu.

| Menu | What it does |
|---|---|
| List ... deployed in this guild | The interactions registered only in this guild, then [details](#interaction-details) on demand. |
| List all ... available in this guild (global + guild) | One table with the global interactions and the interactions specific to this guild: everything members of the guild can see. The `GuildID` column shows `Global` for the global ones. Then [details](#interaction-details) on demand. |
| List local ... files for this guild | The guild files that have this guild in their `id`, deployed or not, then [details](#interaction-details) on demand. |
| Deploy local to this guild | Lists the guild files where this guild is `null`, then creates the selected ones **in this guild only**. |
| Add a guild ... to this guild | Lists the guild files **not deployed in this guild**, even if they do not target it, then creates the selected ones in this guild and adds it to their `id`. See [below](#adding-a-guild-interaction-to-another-guild). |
| Update in this guild | Shows the guild interactions on Discord, then the guild files with an ID for this guild, and updates the selected ones **in this guild only**. |
| Delete from this guild | Lists the guild interactions of this guild on Discord and deletes the selected ones. |
| Save this guild's ... into local files | See [Save](#save-deployed-interactions-into-local-files). |
| Change guild | Asks for another guild and stays in the Guild menu. |

<details>
<summary>2.0.7 and older</summary>

The global + guild listing printed two tables (`Global Command` and `Specific Command to this guild`).
</details>

### A file for several guilds

A guild file can target several guilds:

```json
"id": {
  "123456789012345678": null,
  "234567890123456789": null
}
```

Deploy it from the Guild menu of **each** guild. Only the chosen guild gets an ID, the other guilds stay `null` (pending) in the file until you deploy them from their own Guild menu. The same goes for update in the Guild menu: an update in one guild does not change the other guilds, and their IDs are kept in the file. To update or delete it in all its guilds at once, use the [All guilds menu](#all-guilds-menu).

A guild file can also have no guild yet (`"id": {}`, see [[Generating Interactions|Generating-Interactions#guild-specific-step]]). It is never deployed until you use "Add a guild ... to this guild" in the Guild menu of a guild.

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

## All guilds menu

Guild interactions (`"command_scope": "guild"`) in every guild the bot is in, at once. Global interactions never appear here. Menu title: `CommandManager - All guilds`.

| Menu | What it does |
|---|---|
| List guild ... deployed per guild | Fetches the guild interactions of every guild from Discord, then [details](#interaction-details) on demand. |
| Count ... per guild | One line per guild the bot is in: number of global interactions, of guild interactions, and total. |

Listing and counting per guild send one request per guild, queued by Discord's rate limits: for a bot in hundreds of guilds it takes a while. In a terminal, the number of guilds already fetched is shown (`📡 12/340 guild(s) fetched`) and updated on the same line.

<details>
<summary>2.2.0 and older</summary>

Nothing was printed while the guilds were fetched, and "Count" printed `Getting all guilds...` once they were already fetched.
</details>
| Update in all their guilds | Lists the local guild files deployed in at least one guild, and updates the selected ones in **every** guild where they are deployed. |
| Delete from all guilds | Lists the guild interactions from Discord (as in "List"), and deletes the selected ones from **every** guild. |

### List per guild

```
📡 Getting the guild commands of 3 guild(s)...

📡 3/3 guild(s) fetched

2 guild commands(s) found

┌─────────┬──────────┬─────────┬────────┬──────────────┐
│ (index) │ Name     │ Type    │ Guilds │ Local file   │
├─────────┼──────────┼─────────┼────────┼──────────────┤
│ 0       │ 'wiki'   │ 'Slash' │ 3      │ 'wiki.json'  │
│ 1       │ 'report' │ 'Slash' │ 1      │ '(none)'     │
└─────────┴──────────┴─────────┴────────┴──────────────┘
```

- The interactions of all guilds are grouped by **type and name**: an interaction deployed in 3 guilds is one line, with `Guilds` = 3. Its details show the ID in each guild.
- `Local file` is the guild file with the same type and name that holds one of its IDs, or else that targets one of its guilds. `(none)` if the interaction only exists on Discord, or if the only files with this name target other guilds.

<details>
<summary>2.3.1 and older</summary>

`Local file` was found by type and name only: when several files defined the same name for different guilds, the same file was shown for every guild, even one it does not target.
</details>

### Update in all their guilds

Same as [Update](#update), for guild files only: each selected interaction is updated in every guild where it has an ID, in parallel. A failing guild is reported (`<name>: Guild <id>: <message>`) and does not stop the others. All the IDs of the file are kept.

### Delete from all guilds

The list comes from Discord, so interactions without a local file can be deleted too. After the [confirmation](#delete), each selected interaction is deleted from every guild where it is deployed (`<name> deleted in guild <id>`). A guild where the deletion fails keeps its ID in the local file; the others are set back to `null` (see [Delete](#delete)).

## Interaction details

The tables only show the name, type, description, permissions and IDs. After a List action, the CLI asks:

```
Numbers to see the details (separated by a comma, or Enter to go back):
```

- Type one or more numbers of the table (`0`, `0,2`) to print the details of these interactions. The question is asked again, so you can look at other interactions.
- Press **Enter** to go back to the menu directly (no "Press Enter to continue").
- An invalid or out of range number prints `Invalid number` and the question is asked again.
- Nothing is asked when the table is empty.

Example for a guild slash command read from a local file:

```
/wiki - Search the wiki   (Slash, guild, 123456789012345678 → 1283746501928374999, 234567890123456789 → not deployed)
Permissions  : BanMembers
Contexts     : SERVER_CHANNEL, BOT_DM
Integration  : Discord default
NSFW         : no
Localizations: fr (name, description)
File         : wiki.json
Options:
  ├─ search (SUB_COMMAND) - Search the wiki
  │  ├─ query (STRING, required, length 1-100, autocomplete) - Words to search
  │  └─ page (INTEGER, min 1) - Page number
  │     choices: First = 1
  └─ random (SUB_COMMAND) - Random page
```

| Line | Content |
|---|---|
| Title | `/name - description` for a slash command, the name for a context menu. In parentheses: the type, then the scope with its IDs (`global, ID <id>` or `global, ID not deployed`; for a guild interaction, each guild with its ID or `not deployed`). |
| `Permissions` | The permission names (and `Unknown (<bit>)` for a permission [too recent](Scopes-and-Permissions#permissions-added-recently-by-discord) to have a name), `Administrators only`, or `Everyone`. Computed like when deploying (see [[Scopes and Permissions|Scopes-and-Permissions#permissions]]). |
| `Contexts` | `SERVER_CHANNEL`, `BOT_DM`, `GROUP_DM`, or `Discord default` when the field is not set. |
| `Integration` | `GUILD_INSTALL`, `USER_INSTALL`, or `Discord default`. |
| `NSFW` | `yes` or `no`. |
| `Localizations` | Only if the interaction has some: each locale with the localized fields (`name`, `description`). |
| `File` | Only for local files: the file name. |
| `Options` | Slash commands only: the options as a tree, or `none`. |

Each option shows its type, then `required`, the length limits (`length <min>-<max>`, 0 and 6000 when only one is set), `min` / `max` values, `autocomplete`, the allowed `channels` (for example `Text / Voice`), and its description. Choices are printed under the option as `name = value` (string values in quotes). Subcommands and groups show their own options below them.

In the real CLI output, the name and the description of the title and of each option are separated by a long dash.

<details>
<summary>2.0.7 and older</summary>

There was no details view: only the table was printed, and options, contexts, integration types, NSFW and localizations could only be read in the files.
</details>

## Deploy

1. The files not deployed yet in the scope are listed (global files without `id`, or guild files where the chosen guild is `null`).
2. Select the interactions (see [[selection|CLI-Navigation#selecting-interactions]]).
3. For each interaction:
   - **global**: `POST /applications/{app}/commands`, the returned ID is written in `id`.
   - **guild**: `POST /applications/{app}/guilds/{guild}/commands`, the returned ID is written for that guild in `id`. On failure (`⚠️ Guild <id>: <message>`), the guild stays `null` so you can try again.
4. `<n>/<total> deployed` is printed.

After the creation, the file is read again and only its `id` changes (and `default_member_permissions`, updated to match `default_member_permissions_string` when it is set). You can keep editing the file while choosing the interactions: your edits are kept, they are sent at the next Update. If the file was removed, or its scope changed in the meantime, the interaction is still created but its ID is not saved:

```
[ERROR] ping: deployed with the ID 1283746501928374650, but ping.json is missing or no longer global: the ID was not saved
```

Deploy the file again: Discord finds the interaction by its name and the ID is saved.

> Discord treats a creation with the **name of an existing interaction** (same type, same scope) as an update of that interaction. Deploying a file whose name is already used on Discord therefore overwrites the existing interaction and links the file to it. Its ID, and the admins' permission overrides, are kept.

Two local files with the same type and name in the same scope (both global, or guild files sharing a guild) would end up as **one** interaction on Discord, with the same ID in both files: deleting one would clear the ID of the other. The local listings warn about them:

```
[WARN] ping.json and ping_copy.json both define the Slash "ping" globally: Discord keeps only one of them
```

Rename one of the interactions, or remove the duplicated file.

<details>
<summary>2.0.7 and older</summary>

- The whole file content was sent, including `command_scope` and `id`.
- Before 2.0.6, guild commands already deployed in every guild were still listed.
- Before 2.0.0 guild commands used a `guild_ids` list (see [[Interaction Files|Interaction-Files#old-file-formats]]). 1.1.0 added deploying to several guilds with one ID per guild.
- Before 1.0.21 the CLI checked the existing commands before deploying, instead of relying on Discord's upsert.
</details>

<details>
<summary>2.2.0 and older</summary>

Duplicated local files were not reported.
</details>

<details>
<summary>2.3.1 and older</summary>

The file was saved from the copy read when listing, with its new IDs: an edit made to the file while choosing the interactions was lost. Update did the same.
</details>

## Update

Edit the file first, then run the update. The interactions deployed on Discord are shown first (`ACTUAL DEPLOYED ...`), then the local files you can update (`ACTUAL LOCAL ...`).

What is sent (`PATCH`, globally or in the chosen guild):
- only the [[fields known by Discord|Interaction-Files#fields-sent-to-discord]],
- the permissions computed from the file ([[rules|Scopes-and-Permissions#permissions]]), `null` meaning everyone,
- a reset value for the fields **removed from the file**, because Discord's PATCH only changes the fields it receives: `name_localizations: null`, `nsfw: false`, `contexts: null`, for slash commands `description_localizations: null`, `options: []`, and for global interactions `integration_types` set to the installation types of the application (the ones enabled in the Installation tab of the Developer Portal, which Discord also uses for a new interaction).

After the update, the file is read again, and only `default_member_permissions` changes, to match `default_member_permissions_string` when it is set. Its IDs, your own extra fields and the edits made while choosing the interactions stay in the file.

The interaction is found by its **ID**, so you can rename it by changing `name` and updating. You cannot change its type or its scope with an update, see [[Scopes and Permissions|Scopes-and-Permissions#changing-the-scope]].

If the interaction was [already deleted on Discord](#interactions-already-deleted-on-discord), its ID is removed from the file instead.

<details>
<summary>2.0.7 and older</summary>

- Fields removed from a file (options, `nsfw`, `contexts`, localizations, permissions) stayed on Discord, since they were not sent.
- A guild update without a selected guild fell back to a global update, and one failing guild aborted the update for every guild.
- The update stopped at the first interaction without a readable local file.
- Administrators only commands became public, see [[Scopes and Permissions|Scopes-and-Permissions#administrators-only]].
- 1.1.0 limited the update to deployed interactions (told apart by their ID). Before, update and delete could pick the interactions from the local files or from Discord (since 1.0.3).
- 1.0.17 and older: guild commands were updated with the global route (fixed in 1.0.18).
</details>

<details>
<summary>2.3.1 and older</summary>

`integration_types` removed from a file stayed on Discord after an update.
</details>

## Delete

1. The interactions on Discord are listed: global ones (Global menu), the ones of the chosen guild (Guild menu), or the guild interactions of every guild (All guilds menu).
2. Select the interactions, then confirm: `Delete ping, ban globally? (y/n)` (`from guild "<name>"` in the Guild menu, `from every guild they are deployed in` in the All guilds menu). `n` prints `Cancelled` and nothing is deleted.
3. Each one is deleted: `<name> deleted globally`, `<name> deleted in guild <guild name>`, or, from the All guilds menu, in every guild where it is deployed.
4. Then every local file of the manager folder is checked for the deleted IDs:
   - global file: `id` is removed,
   - guild file: the guild is set back to `null`.

Only successful deletions are cleaned from the files: a guild where the deletion failed keeps its ID. The list comes from Discord, so you can also delete interactions that have no local file.

After deleting a guild interaction, its guild stays in the file with `null`: the next Deploy in that guild creates it again. Remove the guild key from `id` if you do not want it there anymore.

### Interactions already deleted on Discord

An interaction can be deleted without the CLI: from the Developer Portal, by another tool, or by your bot. Its local file still has its ID, so Deploy skips it. When Discord answers that the interaction (or its guild) no longer exists, to a Delete or an Update, the CLI removes its ID from the file, like after a normal deletion:

```
[WARN] ping (guild 123456789012345678): already deleted on Discord, its ID is removed from the local file
```

The file can then be deployed again. Delete lists the interactions from Discord, where this one no longer is: use Update to clean such a file.

This only happens when Discord answers "not found". If the bot left a guild, Discord refuses the access instead (`Missing Access`): the ID of that guild stays in the file, remove it by hand.

<details>
<summary>2.3.1 and older</summary>

The ID stayed in the file: Deploy skipped the file, Update failed every time and Delete did not list the interaction. The ID had to be removed by hand.
</details>

<details>
<summary>2.2.0 and older</summary>

The selected interactions were deleted right away, without confirmation, even with `all`.
</details>

> **Warning:** an interaction deployed again after a delete gets a new ID. The permission overrides that server admins set on the old one (Server Settings > Integrations) do not carry over. To change an interaction, use Update instead. See [[Scopes and Permissions|Scopes-and-Permissions#server-permission-overrides]].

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
  "command_scope": "global",
  "id": "1283746501928374650"
}
```

The Discord fields are the ones returned by Discord, the last two are added by the CLI. An interaction with permissions also gets their names in `default_member_permissions_string` (for example `["BanMembers"]`). It is left out when the interaction has no permission, or when the bitfield contains a permission that `discord-api-types` has no name for yet (see [[Scopes and Permissions|Scopes-and-Permissions#permissions-added-recently-by-discord]]). A saved guild interaction has `"command_scope": "guild"` and `"id": { "<guildId>": "<commandId>" }`.

- The file name is the interaction name. Characters that are not allowed in file names (`/ \ : * ? " < > |`) are replaced by `_`, and a name that is a Windows device name gets `_` before it (`aux` is saved as `_aux.json`).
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

<details>
<summary>2.3.1 and older</summary>

- Interactions without permission were saved with `"default_member_permissions_string": []`, which made an edited `default_member_permissions` ineffective (see [[Scopes and Permissions|Scopes-and-Permissions#how-the-value-sent-to-discord-is-computed]]).
- An interaction named like a Windows device (`aux`, `con`...) could not be saved on Windows.
</details>

Next: [[Scopes and Permissions|Scopes-and-Permissions]]
