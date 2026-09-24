# Interaction Files

Each interaction is one JSON file:
- slash commands in `<folder>/commands/`
- context menus in `<folder>/context_menu/`

`<folder>` is `./handlers` by default (see [[Installation and Configuration|Installation-and-Configuration]]). The file name does not matter, except that files whose name **starts with** `example` (any case) are ignored.

You can write these files by hand, create them with the [[generators|Generating-Interactions]], or start from the files saved with "Save deployed ... into local files" (see [[Managing Interactions|Managing-Interactions#save-deployed-interactions-into-local-files]]).

## Examples

A global slash command, already deployed:

```json
{
  "command_scope": "global",
  "name": "ping",
  "description": "Check the bot latency",
  "type": 1,
  "default_member_permissions_string": ["ManageMessages"],
  "default_member_permissions": "8192",
  "contexts": [0, 1],
  "integration_types": [0],
  "options": [
    {
      "type": 5,
      "name": "ephemeral",
      "description": "Only show the answer to you",
      "required": false
    }
  ],
  "id": "1283746501928374650"
}
```

A message context menu for two guilds, deployed in the first one only:

```json
{
  "command_scope": "guild",
  "name": "Translate",
  "type": 3,
  "id": {
    "123456789012345678": "1283746501928374999",
    "234567890123456789": null
  }
}
```

## Fields

### Fields used by the CLI only

These fields are **never sent to Discord**.

| Field | Type | Description |
|---|---|---|
| `command_scope` | `"global"` or `"guild"` | **Required.** Where the interaction is deployed. |
| `id` | depends on the scope | Discord ID(s), written by the CLI. See [below](#the-id-field). |
| `default_member_permissions_string` | `string[]` | Permission names, converted to `default_member_permissions` when sending. See [[Scopes and Permissions|Scopes-and-Permissions#permissions]]. |

Any other field that Discord does not know (a comment, your own metadata...) is **kept** in the file when the CLI rewrites it, and is not sent either.

### Fields sent to Discord

Only these fields are sent when deploying or updating:

| Field | Slash command | Context menu | Notes |
|---|---|---|---|
| `type` | `1` | `2` (user) or `3` (message) | **Required.** |
| `name` | required | required | Slash command names are lowercase, 1 to 32 characters. Context menu names are 1 to 32 characters, spaces and case allowed. |
| `name_localizations` | yes | yes | |
| `description` | **required** | never sent | 1 to 100 characters. |
| `description_localizations` | yes | never sent | |
| `options` | yes | never sent | Options, subcommands and groups. |
| `default_member_permissions` | yes | yes | Always sent, computed from the permission fields (`null` = everyone). |
| `contexts` | yes | yes | `0` guild channels, `1` bot DM, `2` group DMs and other DMs. |
| `integration_types` | yes | yes | `0` guild install, `1` user install. |
| `nsfw` | yes | yes | |
| `dm_permission` | yes | yes | Deprecated by Discord, use `contexts` instead. Still sent if present. |
| `default_permission` | yes | yes | Deprecated by Discord. Still sent if present. |

`description`, `description_localizations` and `options` are dropped for context menus, even if they are in the file, because Discord rejects them.

The field names and values are the ones of the Discord API, see [Application command object](https://docs.discord.com/developers/interactions/application-commands#application-command-object).

<details>
<summary>2.0.7 and older</summary>

- The whole file was sent to Discord, including `command_scope`, `id` and the internal `filename`.
- Fields such as `name_localizations`, or your own fields, could be lost when the CLI rewrote the file.
- 2.0.6 and older: context menus were given a default `"Context menu"` description, which Discord rejects (fixed in 2.0.7). Descriptions and options present in a context menu file were still sent until 2.1.0.
</details>

## The `id` field

The CLI fills `id` when an interaction is deployed and cleans it when it is deleted. Its shape depends on `command_scope`:

| `command_scope` | `id` | Meaning |
|---|---|---|
| `global` | absent | Not deployed. |
| `global` | `"1283..."` | Deployed, this is the Discord ID. |
| `guild` | `{}` | No guild yet. Add one with "Add a guild ... to this guild" in the Guild menu. |
| `guild` | `{ "<guildId>": null }` | Must be deployed in this guild, not done yet. |
| `guild` | `{ "<guildId>": "1283..." }` | Deployed in this guild, with this Discord ID. |

A guild interaction is **one file for several guilds**: each guild gets its own Discord ID. `id` is required for guild interactions and must be an object.

The ID is how the CLI finds the interaction on Discord for update and delete. Do not copy an ID from another bot or another environment: use the [[Dev Mode|Dev-Mode]] instead.

The CLI writes a file into a temporary file first (`<name>.json.<pid>.tmp`), then renames it over the old one: a crash or a full disk never leaves a half written file with its IDs lost. A `.tmp` file left by a crash is never read and can be deleted.

<details>
<summary>2.2.0 and older</summary>

The files were overwritten in place: an interrupted write left a truncated file, then reported as invalid JSON, and its IDs had to be found again on Discord.
</details>

## Validation

Every file is checked when it is read. An invalid file is skipped and reported with `Invalid interaction file <path>: <reason>`:

| Rule | Error message |
|---|---|
| The file contains a JSON object | `Expected an interaction object, got array` |
| `name` is a non empty string | `Expected 'name' string, got ...` |
| `type` is `1`, `2` or `3` | `Expected SlashCommand (1) or ContextMenuCommand (2\|3), got type ...` |
| A slash command has a string `description` | `Expected SlashCommand 'description' string, got ...` |
| `default_member_permissions_string`, if present, is a list of strings | `Expected 'default_member_permissions_string' string[], got ...` |
| Every name of `default_member_permissions_string` is a Discord permission (case sensitive) | `Unknown permission in 'default_member_permissions_string': "..."` |
| `default_member_permissions`, if present, is `null`, a string of digits (`"8"`) or a whole number | `Expected 'default_member_permissions' to be a permission bitfield or null, got ...` |
| `options` of a slash command, if present, is a list of objects with a `type` (`1` to `11`), a string `name` and a string `description`, the same for the nested `options` | `Expected 'options[0].options[1].description' string, got ...` (the path of the invalid option) |
| `contexts`, if present, is `null` or a list of `0`, `1`, `2` | `Expected 'contexts' list of 0, 1, 2, got ...` |
| `integration_types`, if present, is `null` or a list of `0`, `1` | `Expected 'integration_types' list of 0, 1, got ...` |
| `nsfw`, if present, is `true` or `false` | `Expected 'nsfw' boolean, got ...` |
| `command_scope` is `global` or `guild` | `Expected 'command_scope' 'guild'\|'global', got ...` |
| A guild interaction has an `id` object | `Expected guild 'id' Record<string, string\|null>, got ...` |
| The keys of a guild `id` are guild IDs (17 to 20 digits) | `Expected guild IDs as keys of 'id', got ...` |
| Each value of a guild `id` is `null` or a Discord ID | `Expected the ID in guild <guildId> to be null or a Discord ID, got ...` |
| A global interaction has no `id`, or a Discord ID (`""` is still accepted, older generators wrote it) | `Expected global 'id' to be a Discord ID or missing, got ...` |

A file that is not valid JSON is reported with `Failed to read JSON file <path>: ...`.

The type must also match the folder: slash commands (`1`) in `commands/`, context menus (`2`, `3`) in `context_menu/`. A file in the wrong folder is skipped and reported with `<path>: a Message Context Menu does not belong in the commands folder` (or `a Slash ... in the context_menu folder`). Move it to the right folder.

The CLI does not check everything Discord checks (option rules, lengths, limits...). Discord reports those errors when you deploy or update.

<details>
<summary>2.2.0 and older</summary>

- 2.2.0 and older: the type was not compared to the folder. A context menu in `commands/` was deployed by the Command Manager, which then never listed it from Discord nor cleaned its ID once deleted from the ContextMenu Manager.
- 2.2.0 and older: unknown permission names were only ignored with a warning (see [[Scopes and Permissions|Scopes-and-Permissions#permissions]]).
- 2.2.0 and older: `options`, `contexts`, `integration_types` and `nsfw` were not checked, a mistake was only reported by Discord, without the file name.
- 2.2.0 and older: `default_member_permissions` was not checked. A value such as `"abc"` emptied the **whole** listing (every file disappeared), instead of only skipping that file.
- 2.0.7 and older: the guild IDs and the interaction IDs were not checked, a mistyped ID only failed on Discord.
- 2.0.1 to 2.0.7: `default_member_permissions_string` was not checked, and an unreadable file could be reported twice.
- Before 2.0.1: files were not validated at all.
</details>

## Ignored files

Files whose name **starts with** `example` (`example.json`, `Example_ban.json`...) are never read: not by the listings, deploy and update, nor when the IDs are cleaned after a deletion. Use this to keep templates next to your real interactions, they do not even need to be valid.

<details>
<summary>2.2.0 and older</summary>

- 2.1.0 to 2.2.0: cleaning the IDs after a deletion read the example files too, and reported the invalid ones.
- 1.0.16 to 2.0.7: any file whose name **contains** `example` was ignored (`my_example_cmd.json` too).
</details>

## Old file formats

<details>
<summary>Before 2.0.0: guild_ids</summary>

Guild commands were written with a `guild_ids` list and no `command_scope`:

```json
{
  "name": "ping",
  "description": "Check the bot latency",
  "type": 1,
  "guild_ids": ["123456789012345678", "234567890123456789"]
}
```

Before 1.0.20 the field was called `guildID`, and there was no `dm_permission` field.

To migrate a file to the current format:
1. Add `"command_scope": "guild"` (or `"global"` if there was no guild list).
2. Replace `guild_ids` by an `id` object, with one key per guild.
3. For each guild, put the Discord ID of the command if it is already deployed (see "List ... deployed in this guild" in the Guild menu), or `null` if not.

```json
{
  "command_scope": "guild",
  "name": "ping",
  "description": "Check the bot latency",
  "type": 1,
  "id": {
    "123456789012345678": "1283746501928374650",
    "234567890123456789": null
  }
}
```
</details>

Next: [[Generating Interactions|Generating-Interactions]]
