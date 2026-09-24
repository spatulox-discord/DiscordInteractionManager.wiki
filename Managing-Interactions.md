# Managing Interactions

`Manage Interactions` has two managers with the same menus:
- **Command Manager**: slash commands (type `1`), files in `commands/`
- **ContextMenu Manager**: user and message context menus (types `2` and `3`), files in `context_menu/`

Each manager only sees its own interaction types, on Discord and in the files.

```
1. List commands
2. Deploy local
3. Update remote
4. Delete remote
5. Back
```

| Action | Reads | Changes on Discord | Changes in the files |
|---|---|---|---|
| List | Discord | nothing | nothing (except "Save global") |
| Deploy local | local files not deployed yet | creates the interactions | writes the new IDs |
| Update remote | local files already deployed | edits the interactions | rewrites the files with the result |
| Delete remote | Discord | deletes the interactions | removes the deleted IDs |

## List

All the listings read **Discord**, not your files.

| Menu | What it shows |
|---|---|
| List Global ... | The global interactions of the bot. |
| List Specific ... for a Guild | Asks for a guild, shows the interactions registered only in that guild. |
| List ... for a Guild | Asks for a guild, shows two tables: `Global Command` and `Specific Command to this guild`, which is everything members of that guild can see. |
| Count ... per Guilds | One line per guild with the number of global interactions, of guild interactions, and the total. |
| Save global ... into local file | See below. |

### Save global interactions into local files

Lists the global interactions, then writes each one to `generated_commands/` (or `generated_context_menu/`, with `_dev` in [[dev mode|Dev-Mode]]), in the [[local file format|Interaction-Files]]:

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

The Discord fields are the ones returned by Discord, the last three are added by the CLI.

- The file name is the interaction name. Characters that are not allowed in file names (`/ \ : * ? " < > |`) are replaced by `_`.
- When two interactions have the same name (a user and a message context menu can), the second one gets its type as suffix: `Report_3.json`.
- An existing file with the same name is overwritten.
- The CLI never reads the `generated_*` folders. To manage these interactions with the CLI (for example for interactions created by another tool), move the files into `commands/` or `context_menu/`: they already contain the Discord ID, so update and delete work on them right away.

Only global interactions are saved, not guild ones.

<details>
<summary>2.0.7 and older</summary>

- The raw name was used as file name: a `/` in the name broke the path, and a user and a message context menu with the same name overwrote each other.
- The options, the `nsfw` flag and the localizations of slash commands were not saved.
- Count per guild printed one header per guild.
- 1.0.21 added this action. 1.1.0 added "List ... for a Guild" (global and guild interactions together) and the separate "Count" action.
</details>

## Deploy

`Deploy local` creates interactions on Discord from your files.

1. The local files **not deployed yet** are listed:
   - global interactions without `id`,
   - guild interactions with at least one guild set to `null` (only those guilds are shown in the `GuildID` column).

   Fully deployed files are hidden.
2. Select the interactions (see [[selection|CLI-Navigation#selecting-interactions]]).
3. For each interaction:
   - **global**: `POST /applications/{app}/commands`, the returned ID is written in `id`.
   - **guild**: `POST /applications/{app}/guilds/{guild}/commands` for each guild set to `null`, and each returned ID is written in `id`. A failing guild is reported (`⚠️ Guild <id>: <message>`) and stays `null`, so you can deploy it again later.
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

`Update remote` sends the content of your files to interactions **already deployed**. Edit the file first, then run the update.

`Do you want to update a global command or a specific guild command (y=global/n=specific)`

**y (global)**
1. The global interactions on Discord are shown (`ACTUAL DEPLOYED ...`), then the local files that have an ID (`ACTUAL LOCAL ...`): global files, and guild files deployed in at least one guild.
2. After the selection:
   - a global interaction is updated globally (`<name> updated globally`),
   - a guild interaction is updated in **every guild where it is deployed**. Guilds are updated in parallel, a failing guild is reported and does not stop the others.

**n (specific)**
1. Choose a guild. Its interactions on Discord are shown, then the local guild files deployed in that guild.
2. The selected interactions are updated in that guild only.

What is sent (`PATCH`):
- only the [fields known by Discord](Interaction-Files#fields-sent-to-discord),
- the permissions computed from the file ([[rules|Scopes-and-Permissions#permissions]]), `null` meaning everyone,
- a reset value for the fields **removed from the file**, because Discord's PATCH only changes the fields it receives: `name_localizations: null`, `nsfw: false`, `contexts: null`, and for slash commands `description_localizations: null`, `options: []`.

After a successful update, the file is rewritten with what was sent and its IDs are kept (for a guild file, the IDs of the other guilds are kept too). Your own extra fields stay in the file.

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

`Delete remote` removes interactions from Discord.

`Do you want to delete a global command or a specific guild command (y=global/n=specific)`

1. **y**: the global interactions on Discord are listed. **n**: choose a guild, its interactions on Discord are listed.
2. Select the interactions. Each one is deleted: `<name> deleted globally` or `<name> deleted in guild <guild name>`.
3. Then every local file of the manager folder is checked for the deleted IDs:
   - global file: `id` is removed,
   - guild file: the guild is set back to `null`.

Only successful deletions are cleaned from the files.

The list comes from Discord, so you can also delete interactions that have no local file.

After deleting a guild interaction, its guild stays in the file with `null`: the next Deploy will create it again in that guild. Remove the guild key from `id` if you do not want it there anymore.

<details>
<summary>2.0.7 and older</summary>

- A failed deletion still removed the ID from the local file.
- Global deletions printed `deleted for undefined`.
- 1.0.17 and older: guild commands could not be deleted, and commands could be deleted twice (fixed in 1.0.18).
</details>

Next: [[Scopes and Permissions|Scopes-and-Permissions]]
