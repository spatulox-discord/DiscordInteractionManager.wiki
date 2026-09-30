# Changelog

The full list of changes, version by version, is in [`CHANGELOG.md`](https://github.com/spatulox-discord/DiscordInteractionManager/blob/main/CHANGELOG.md) in the repository.

Main steps:

| Version | Highlights |
|---|---|
| Unreleased | [[Web UI|Web-UI]]: a Local files list with the status of every file, and To update only lists the files that differ from Discord (or are no longer on it), with their differences, and their details show the version on Discord. The interactions listed from Discord keep their localizations, also when saved into files. |
| 2.4.0 | Local [[web UI|Web-UI]] (`dim web`, or "Open Web UI" in the main menu): lists, deploy, update, delete, and a visual builder for the files. The builder and the generators share the same rules. "Save ... into local files" prints one line at the end instead of one per file, and the deploy errors are logged as `[ERROR] Guild <id>: ...`. |
| 2.3.2 | Ctrl+C quits right away, the IDs of interactions deleted outside the CLI are cleaned, edits made to a file during a deploy or an update are kept, interactions without permission are saved without an empty permission list, `integration_types` reset on update, file names refused by Windows. |
| 2.3.0 | Confirmation before deleting, warning for duplicated local files, stricter validation of the local files (options, contexts, permission names, folder), `exit` quits from any menu, safe writes of the local files, Node 18.17. |
| 2.2.0 | Same as 2.1.0, which was never published on npm. |
| 2.1.0 | Global / Guild / All guilds menus, guild picker in the generators, details view after a listing, "Add a guild ... to this guild", `DISCORD_BOT_CLIENTID` and `discord.js` no longer needed, only Discord fields are sent, update resets removed fields, generators follow Discord's option rules, `dm_permission` step removed, many fixes. |
| 2.0.7 | `discord.js` becomes a peer dependency, context menus no longer get a description. |
| 2.0.1 | Local files are validated. |
| 2.0.0 | New file format: `command_scope` and an `id` record per guild, replacing `guild_ids`. |
| 1.1.0 | Guild commands deployed to several guilds, "Count per guild". |
| 1.0.21 | Save remote interactions into local files. |
| 1.0.15 | Dev mode (`DISCORD_BOT_DEV`). |
| 1.0.3 | `DISCORD_INTERACTION_FOLDER`, NSFW flag. |
| 1.0.0 | First version. |

Each page of this wiki describes the behavior of older versions in collapsible blocks.
