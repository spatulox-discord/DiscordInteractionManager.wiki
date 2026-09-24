# Generating Interactions

`Generate Files` asks questions step by step and writes a ready to deploy [[interaction file|Interaction-Files]]. Nothing is sent to Discord: deploy the file afterwards with [[Deploy local|Managing-Interactions#deploy]].

```
Generate Files
├── 1. Generate Slash Command Template   → Generate Slash Command
└── 2. Generate Context Menu Template    → Generate Context Menu
```

Every prompt is validated: an empty or invalid answer prints a warning and the question is asked again.

## Slash command generator (7 steps)

### 1/7 Base
- **Name**: 1 to 32 characters, lowercase. Letters of any alphabet, digits, `-`, `_` and `'` (for example `ping`, `liber-thé`). This is Discord's name rule.
- **Description**: 1 to 100 characters. Leading and trailing spaces are removed, a blank description is asked again.
- **NSFW? (y/n)**: adds `"nsfw": true`.

### 2/7 Command Permissions
See [Permissions step](#permissions-step).

### 3/7 Context and 4/7 Integration Type
See [Contexts and integration types](#contexts-and-integration-types).

### 5/7 Options/Subcommands
`Add options/subcommands? (y/n)`. See [Options](#options).

### 6/7 Guild Specific
See [Guild specific step](#guild-specific-step).

### 7/7 Save
See [Saving the file](#saving-the-file).

## Context menu generator (6 steps)

### 1/6 Menu Type
- **Type**: `2` user context menu (right click on a user), `3` message context menu (right click on a message).
- **Name**: 1 to 32 characters, spaces and upper case allowed. Leading and trailing spaces are removed.
- **NSFW? (y/n)**

### 2/6 Command Permissions, 3/6 Context, 4/6 Integration Type, 5/6 Guild Specific, 6/6 Save
Same as the slash command generator, see the sections below. A context menu has no description and no options.

<details>
<summary>2.0.7 and older</summary>

- A `DM Permissions` step asked `Authorize DM ? (y/n)` and wrote `dm_permission`, which Discord deprecated in favor of `contexts`. The generators had 8 (slash) and 7 (context menu) steps.
- The contexts and integration types steps were mandatory.
- Slash command and option names only accepted `a-z`, `0-9`, `-` and `_`, so names such as `liber-thé` were refused.
- A context menu name made only of spaces was accepted.
- 1.0.17 added the contexts step, 1.0.23 the integration types step.
- 1.0.0 also had a modal generator, removed in 1.0.1.
</details>

<details>
<summary>2.2.0 and older</summary>

Descriptions and choice names were saved as typed: the surrounding spaces counted in the length, and a description made of spaces was accepted, then rejected by Discord.
</details>

## Permissions step

All Discord permissions are listed with a number:

```
Valid Permissions:
0. CreateInstantInvite
1. KickMembers
2. BanMembers
3. Administrator
...
Permission numbers (comma-separated, 'everyone', or leave empty):
```

- `2,5`: members need **all** the selected permissions to see the command. The file gets both `default_member_permissions_string` (names) and `default_member_permissions` (bitfield).
- `everyone` or empty: no permission field, everybody can use the command.

Each permission appears once. Deprecated aliases (such as `ManageEmojisAndStickers`) are hidden, but still accepted if you write them in a file.

To make a command visible to administrators only, see [[Scopes and Permissions|Scopes-and-Permissions#administrators-only]].

<details>
<summary>2.0.7 and older</summary>

- Permissions with an alias were listed twice.
- The out of range number (equal to the list size) was accepted.
- 1.0.2 and older: `default_member_permissions` was computed from the raw input instead of the selected permissions (fixed in 1.0.3).
</details>

## Contexts and integration types

```
Contexts (0=SERVER_CHANNEL, 1=BOT_DM, 2=GROUP_DM) separated by commas, "all", or leave empty for Discord's default:
Integration types (0=GUILD_INSTALL, 1=USER_INSTALL) separated by commas, "all", or leave empty for Discord's default:
```

| Value | Contexts: where the command can be used | Integration types: how the app is installed |
|---|---|---|
| `0` | Guild channels | Installed in a guild |
| `1` | DMs with the bot | Installed on a user account |
| `2` | Group DMs and other DMs | |

Leave empty to not write the field and keep Discord's default. `all` selects every value. Duplicates are removed.

See Discord's [contexts](https://docs.discord.com/developers/interactions/application-commands#interaction-contexts) and [installation context](https://docs.discord.com/developers/resources/application#installation-context) documentation.

## Options

After `Add options/subcommands? (y/n)`, each option is built with:

1. **Type**, among the types allowed at this level (see below):

   | Value | Type | Extra questions |
   |---|---|---|
   | `1` | `SUB_COMMAND` | its own options |
   | `2` | `SUB_COMMAND_GROUP` | its subcommands |
   | `3` | `STRING` | autocomplete, min/max length, choices |
   | `4` | `INTEGER` | autocomplete, min/max value, choices |
   | `5` | `BOOLEAN` | |
   | `6` | `USER` | |
   | `7` | `CHANNEL` | channel types |
   | `8` | `ROLE` | |
   | `9` | `MENTIONABLE` | |
   | `10` | `NUMBER` | autocomplete, min/max value, choices |
   | `11` | `ATTACHMENT` | |

2. **Option name**: same rule as the command name, and unique among its siblings.
3. **Description**: 1 to 100 characters, trimmed like the command description.
4. **Required? (y/n)**: not asked for subcommands and groups.
5. The extra questions of the type.
6. `Another option? (y/n)`.

### Discord's option rules, enforced by the generator

- At the top level, you choose between subcommands/groups **or** regular options: once the first option is added, only the same kind is offered.
- A subcommand group only contains subcommands, and needs at least one (`A subcommand group needs at least one subcommand`).
- A subcommand only contains regular options (no nested subcommand).
- 25 options at most per level (`Maximum of 25 options reached`).
- Required options are moved before the optional ones when saving.

### STRING
- `Autocomplete? (y/n)`: if yes, choices are not asked (Discord does not allow both).
- `Min length (0-6000)` and `Max Length (...-6000)`: whole numbers, optional (leave empty). The maximum is at least the minimum, and at least 1.
- Choices (if no autocomplete): value of 1 to 100 characters, within the min / max length.

### INTEGER and NUMBER
- `Autocomplete? (y/n)`: if yes, choices are not asked.
- `Min value` and `Max value`: optional. Whole numbers for `INTEGER`. The maximum is never below the minimum.
- Choices (if no autocomplete): value must be a whole number (`INTEGER`) or a number (`NUMBER`) within the min / max value, saved as a JSON number.

### Choices
`Add choices (25 max)? (y/n)`, then for each choice a **name** (1 to 100 characters, trimmed) and a **value**, and `Another choice? (y/n)`. The loop stops at 25 choices (`Maximum of 25 choices reached`).

- Names and values are unique: a name or a value already used is asked again (`01` and `1` are the same number).
- Values follow the limits of the option given just before: between `Min value` and `Max value` for `INTEGER` and `NUMBER`, between `Min length` and `Max length` (and 1 to 100 characters) for `STRING`. The prompt shows them, for example `Choice value (integer, ≥ 1, ≤ 10, unique)`.

<details>
<summary>2.2.0 and older</summary>

Choices were not compared with each other nor with the limits of the option: an `INTEGER` option limited to 1-10 could offer 42, and two choices could share a name or a value.
</details>

### CHANNEL
Channel types, separated by commas, or empty (or `all`) for every type. The values are Discord's [channel types](https://docs.discord.com/developers/resources/channel#channel-object-channel-types):

| Value | Label in the CLI | Discord channel type | Description |
|---|---|---|---|
| `0` | Text | `GUILD_TEXT` | text channel |
| `2` | Voice | `GUILD_VOICE` | voice channel |
| `4` | Category | `GUILD_CATEGORY` | category containing up to 50 channels |
| `5` | Announcement | `GUILD_ANNOUNCEMENT` | channel users can follow and crosspost (formerly news) |
| `10` | ThreadAnnouncement | `ANNOUNCEMENT_THREAD` | thread in an announcement channel |
| `11` | ThreadPublic | `PUBLIC_THREAD` | thread in a text or forum channel |
| `12` | ThreadPrivate | `PRIVATE_THREAD` | thread only visible to invited members and `MANAGE_THREADS` |
| `13` | StageVoice | `GUILD_STAGE_VOICE` | voice channel for events with an audience |
| `15` | Forum | `GUILD_FORUM` | channel that only contains threads |
| `16` | Media | `GUILD_MEDIA` | like a forum, for media posts |

`1` (`DM`), `3` (`GROUP_DM`) and `14` (`GUILD_DIRECTORY`, only in Student Hubs) are not offered.

<details>
<summary>2.0.7 and older</summary>

- The labels of `10` and `11` were swapped (`10` was shown as ThreadPublic, `11` as ThreadPublicAnnouncement). The values sent to Discord were right.
- `13` (stage channels) could not be chosen.
</details>

<details>
<summary>2.0.7 and older</summary>

- The Discord option rules were not enforced: subcommands could be mixed with options, `required` was asked for subcommands, option names could be duplicated, there was no 25 options limit, and required options were not moved first.
- Autocomplete was only offered for `STRING` options, and `NUMBER` options could not have choices.
- `INTEGER` and `NUMBER` choice values were saved as strings, which Discord rejects.
- Min/max values were not validated (a maximum below the minimum was accepted).
- `ALL` in upper case produced `[NaN]`.
- 2.0.4 and older: the options were not saved in the generated file (fixed in 2.0.5), and 2.0.2 and older crashed when a command had no option (fixed in 2.0.3).
</details>

## Guild specific step

`Guild specific? (y/n)`:
- **n**: the interaction is global (`"command_scope": "global"`, no `id`).
- **y**: the interaction is a guild interaction (`"command_scope": "guild"`). The guilds of the bot are listed (same table as in [[CLI Navigation|CLI-Navigation#selecting-a-guild]]), then:

  ```
  Guild numbers (separated by a comma), or leave empty to choose them later:
  ```

  - `0,2`: the file gets `"id": { "<guildId>": null, ... }` for these guilds, meaning "to deploy there". Deploy it from the Guild menu of each guild.
  - empty: the file gets `"id": {}`, a guild interaction with no guild yet. The CLI prints `Add it to a guild later with "Add a guild ... to this guild" in the Guild menu`. The same happens when the bot is in no guild.

To get a global interaction, answer **n**: the guild step cannot turn the interaction back into a global one.

See [[Scopes and Permissions|Scopes-and-Permissions]].

<details>
<summary>2.0.7 and older</summary>

- The guild IDs had to be typed (`Guild IDs (separated by comma, or 'none' to cancel)`). Empty or `none` turned the interaction back into a global one.
- Guild IDs of 17, 18 or 20 digits were rejected, so 18 digit guild IDs were silently dropped.
- Global interactions were generated with an empty `id`.
</details>

## Saving the file

1. The final JSON is printed.
2. `Filename :` the name without extension (`.json` is removed if you type it). These names are refused and asked again:
   - `.json` alone, `.`, `..`, and names containing `/` or `\`,
   - names Windows cannot write, so the file works on every system: the characters `: * ? " < > |`, and the names reserved by Windows (`CON`, `AUX`, `NUL`, `COM1`..., in any case),
   - names starting with `example` (`Files whose name starts with "example" are ignored, choose another name`), since such a file would never be read.
3. If the file exists: `"<name>" already exists. Overwrite? (y/n)`. Answer `n` to type another name.
4. `Save this file? (y/n)`: `n` cancels, nothing is written.
5. `File saved: ./handlers/commands/<name>.json`, or `The file could not be saved` if the write failed.

Slash commands go to `commands/`, context menus to `context_menu/` (with `_dev` in [[dev mode|Dev-Mode]]).

<details>
<summary>2.3.1 and older</summary>

- 2.3.1 and older: `.json` alone was accepted as file name, and the file could not be saved at the end (`The file could not be saved`).
- 2.3.1 and older: the characters and device names refused by Windows were accepted, and on Windows the file could not be saved at the end.
- 2.2.0 and older: a name starting with `example` was accepted, and the generated file was then silently ignored.
- 2.0.7 and older: `File saved` was printed even when the write failed, and saving a new file logged `[ERROR] Failed to read JSON file`.
- 2.0.7 and older: a file name could contain path separators.
- 1.0.22 and older: the context menu generator did not ask for a file name, and the name was not asked again when refusing to overwrite (changed in 1.0.23).
</details>

Next: [[Managing Interactions|Managing-Interactions]]
