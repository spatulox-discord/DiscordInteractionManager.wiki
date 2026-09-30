# Web UI

Since 2.4.0, the interactions can also be managed from a local web page instead of the menus of the terminal. It does the same things as [[Managing Interactions|Managing-Interactions]], with the same rules and the same files, and adds a visual builder to create and edit interaction files.

## Start it

```bash
npx dim web
```

```
💠 Discord Interaction Manager, connected as "My Bot"
🌐 Web UI: http://127.0.0.1:3789/#token=2Kx...
Only this URL gives access to the UI. Press Ctrl+C to stop
```

The page opens in your default browser. It stops with Ctrl+C.

| Option | Description |
|---|---|
| `--port <port>` | Port of the page, `3789` by default. When the port is already used, a free one is chosen. `0` always chooses a free one. Any other value than a number from `0` to `65535` stops with `--port expects a port number (0-65535)`. |
| `--no-open` | Only print the URL, without opening the browser. |

The startup is the same as the CLI (see [[Installation and Configuration|Installation-and-Configuration#run]]): the token is read, then checked with Discord.

From the CLI, `Open Web UI` in the main menu starts the same page and prints its URL (`It stops when you exit the CLI`). The menus stay usable meanwhile, and choosing `Open Web UI` again opens the same page.

## Access

- The page is only served on `127.0.0.1`: other computers of your network cannot open it.
- The URL holds a **session token**, created at each start. Only a page opened with this URL can use the interactions of the bot, so other websites open in your browser cannot. The token is removed from the address bar and kept by the tab, so reloading the page works.
- After a restart, the old tabs no longer work: open the new URL printed in the terminal.

## The page

- **Sidebar**: `Slash commands` and `Context menus`, the same split as the Command Manager and the ContextMenu Manager. It also shows the bot name, with a `DEV` badge in [[dev mode|Dev-Mode]].
- **Scope**: `Global`, `Guild` (with a guild picker) or `All guilds`, as the [scope menus of the CLI](Managing-Interactions). `Refresh` lists everything again.
- The folder of the files is shown under the title (`handlers/commands`, or `commands_dev` in dev mode).
- **Four lists**: every **Local file** of the scope, the local files **To deploy**, the local files **To update**, and the interactions **On Discord**.
- **Log**: the messages of every action, the same ones as in the terminal (`info`, `warn`, `error`), with their time. `Clear` empties it.

Click the name of an interaction to see its [[details|Managing-Interactions#interaction-details]] in a panel on the right. Escape or `✕` closes it.

### Local files

Every file of the scope, with its status. It is the only list of the files that are the same as on Discord, since they are neither To deploy nor To update.

| Scope | Files listed |
|---|---|
| Global | every global file |
| Guild | the guild files that target this guild, then the other guild files |
| All guilds | every guild file |

| Status | Meaning |
|---|---|
| `Deployed` | Deployed in the scope. In All guilds, `Deployed in 1/2 guilds` with each guild and its ID in the tooltip. |
| `Differs from Discord` | Also shown next to `Deployed` when the file is not the same as on Discord ([To update](#to-update)). The tooltip lists the fields that differ. In All guilds, `Differs from Discord in 1/2 guilds`. |
| `Not on Discord` | Also shown next to `Deployed` when the ID of the file is not found on Discord (see [To update](#to-update)). |
| `Not deployed`, `Pending`, `Pending in 2 guilds`, `No guild` | Not deployed in the scope yet, as in [To deploy](#to-deploy). |
| `Not in this guild` | Guild scope: a guild file that does not target this guild. Deploy (in To deploy) adds the guild to it. |

### To deploy

| Scope | Files listed |
|---|---|
| Global | global files not deployed yet |
| Guild | guild files not deployed in this guild yet, and the guild files that do not target it |
| All guilds | guild files still pending in some of their guilds, and the guild files with no guild yet |

The **Status** column tells what Deploy does:

| Status | Meaning |
|---|---|
| `Not deployed` | A global file without ID. |
| `Pending` | A guild file that targets this guild (`null` in its `id`). |
| `Adds this guild` | A guild file that does not target this guild: Deploy creates it in this guild and adds the guild to the file, as [[Add a guild ... to this guild|Managing-Interactions#adding-a-guild-interaction-to-another-guild]]. |
| `Pending in 2 guilds` | All guilds: the guilds still `null` in the file, named in the tooltip. |
| `No guild` | All guilds: a guild file with `"id": {}`. It cannot be deployed from All guilds, deploy it from the Guild scope of a guild, or choose its guilds with Edit. |

### To update

The files deployed in the scope that are **not the same as on Discord**: Update sends the edits of the file to Discord. Each file is compared with its interaction in the **On Discord** list, found by its ID, and a file that is the same is not listed (it is still in [Local files](#local-files)). A file deployed in some of its guilds can be in To deploy and To update in All guilds.

The **Differences** column tells why the file is listed:

| Differences | Meaning |
|---|---|
| `Description, Options` | The fields that differ: the file was edited since the last update, or the interaction was changed outside of DIM. In All guilds, one line per guild that differs (`Guild two: Description`). |
| `Not found on Discord` | The ID of the file is not found on Discord: the interaction was deleted outside of DIM (Update then [removes its ID](Managing-Interactions#interactions-already-deleted-on-discord) from the file), or its guild could not be listed (the error is in the log). |
| `Not compared: Discord could not be listed` | The On Discord list failed: every deployed file of the scope is listed, as it cannot be compared. |

The compared fields are the ones sent to Discord (see [[Fields sent to Discord|Interaction-Files#fields-sent-to-discord]]): name, description, permissions, contexts, integration types, NSFW, localizations and options. The values Discord fills in or changes are not counted as differences:
- the permissions are compared as a bitfield, so `default_member_permissions_string` and the same `default_member_permissions` are equal;
- a missing `integration_types` equals the installation types of the application, as Discord sets them;
- a missing field equals its default: `nsfw: false`, `required: false`, `autocomplete: false`, no localizations, no channel types;
- the contexts and integration types of guild interactions are not compared, since Discord only uses them for global interactions;
- Discord removes the emoji variation selectors from the names and descriptions (a choice named `WARNING ⚠️` comes back as `WARNING ⚠`): they are ignored, except in the values of the choices, which Discord keeps as they are;
- the order of the channel types does not matter, the order of the options and choices does.

Click the name of a file of this list (or of Local files) to compare it: the panel shows the details of the **Local file**, then for each interaction on Discord `Same as on Discord`, `Not found on Discord`, or `On Discord: Description differs` followed by its own details (one per guild in All guilds, with the guild name).

<details>
<summary>2.4.0 and older</summary>

There was no Local files list. To update listed every file deployed in the scope, with `Deployed` (or `Deployed in 1/2 guilds`) in a Status column, and the files were not compared with Discord: the details panel only showed the local file. `New ...` and `Delete file` were in To deploy.
</details>

### On Discord

The interactions registered on Discord in the scope, with their ID. In the Guild scope, `Include global` also lists the global interactions, available in the guild too: they are marked `Global` and cannot be deleted from there. In All guilds, each interaction is one line with its number of guilds and its [local file](Managing-Interactions#list-per-guild).

## Actions

Check the interactions in a list, then click the action of the list. Deploy, Update and the deletions ask for a confirmation that names the interactions, Save into files asks too, and the buttons stay disabled until the action ends.

| Button | List | Same as in the CLI |
|---|---|---|
| `Deploy` | To deploy | [Deploy local](Managing-Interactions#deploy), `Add a guild ... to this guild` for the files marked `Adds this guild`. In All guilds, each file is deployed to the guilds still pending in it. |
| `Delete file` | Local files | Deletes the selected **local files** (nothing on Discord). Only files deployed nowhere can be selected, and in the Guild scope, not the ones marked `Not in this guild`. |
| `New slash command` / `New context menu` | Local files | Opens the [builder](#builder) on a new file, as the [[generators|Generating-Interactions]]. |
| `Edit` | Local files, To deploy, To update | Opens the file in the [builder](#builder). |
| `Update` (`Update in all their guilds` in All guilds) | To update | [Update](Managing-Interactions#update). |
| `Delete` (`Delete from all guilds` in All guilds) | On Discord | [Delete](Managing-Interactions#delete), also for interactions without local file. It cannot be undone. |
| `Save into files` | On Discord (Global, Guild) | [Save deployed interactions into local files](Managing-Interactions#save-deployed-interactions-into-local-files). It asks first, since the files with the same name are replaced. |
| `Count per guild` | On Discord (All guilds) | Count ... per guild: global, guild specific and total interactions of each guild. |

## Builder

`New ...` and `Edit` open the builder over the page. It writes the same [[interaction files|Interaction-Files]] as the generators and keeps the fields it does not show (localizations, your own fields...).

| Section | Content |
|---|---|
| File | The file name, for a new file (same rules as the [generators](Generating-Interactions#saving-the-file)). It cannot be renamed afterwards. |
| Interaction | User or Message (context menus), name, description (slash commands), NSFW. The counters show the length of the texts. |
| Permissions | `Everyone`, `Administrators only` (bitfield `"0"`), or `Members with permissions` and the permissions to check (with a filter). A file with only a bitfield shows it as a fourth choice and keeps it. See [[Scopes and Permissions|Scopes-and-Permissions#permissions]]. |
| Availability | Contexts and integration types, none checked for Discord's default. |
| Scope | `Global` or `Guild specific`, then the guilds of the bot to target, searchable by name or ID. Checked guilds stay pending until you deploy them from the Guild scope of the list. |
| Options | Slash commands only. `+ Add option` adds a `STRING` option (or a subcommand where only subcommands are allowed), with its type, name, description, Required, and the fields of its type: autocomplete, min / max length or value, choices, channel types. Subcommands and groups hold their own options. The same [option rules](Generating-Interactions#discords-option-rules-enforced-by-the-generator) as the generator apply. |

- The **Preview** shows the JSON that will be saved. Required options always come first, as Discord wants: checking Required moves the option, and the arrows cannot move a required option below an optional one.
- A moment after each change, the interaction is checked with the rules used when saving, and the errors are listed above the preview with the path of their field (for example `options[0].choices[1].value: integer`).
- While there are unsaved changes, a bar at the bottom offers `Reset` and `Save Changes` (or **Ctrl+S**). The window cannot be closed until the changes are saved or reset: the bar flashes red instead.
- Saving a new file over an existing one asks `<name>.json already exists. Overwrite it?`.

A save only changes the file. Deploy or update it from the list to apply it on Discord.

### What a save keeps

The builder cannot change where an interaction is deployed, only which guilds are still pending:
- The IDs of the file are kept. A new file never gets IDs, even when copied from another one.
- The scope and the type of a deployed interaction cannot change: `The scope of a deployed interaction cannot change: delete it from Discord first, then deploy it again`. See [[Changing the scope|Scopes-and-Permissions#changing-the-scope]].
- A guild the interaction is deployed in cannot be unchecked (`(deployed)` next to its name). Delete it from that guild first.
- `default_member_permissions` follows the checked permissions, as in the generators.

`Delete file` refuses a deployed file (`<file> is deployed: delete the interaction from Discord first, or its IDs would be lost`).

## Good to know

- The web UI and the CLI read and write the same files. When the web UI is opened from the CLI (`Open Web UI`), their deploys, updates, deletes and saves wait for each other. Two separate `dim` commands (for example `dim web` in one terminal and `dim` in another) do not: avoid acting on the same interactions from both at the same time.
- Every refresh of All guilds fetches the interactions of each guild, one request per guild, as the [All guilds menu](Managing-Interactions#all-guilds-menu).
- The comparison with Discord (Local files, To update) uses the On Discord list of the same refresh: it sends no other request. Click `Refresh` after changing an interaction outside of the page.
- The guilds of the bot are read when the page loads: reload the page to see a guild the bot just joined.

Next: [[Interaction Files|Interaction-Files]]
