# CLI Navigation

## Menus

Every menu shows the bot name and a numbered list:

```
💠 Discord Interaction Manager CLI
Connected as "My Bot"
════════════════════════════════════════
1. Manage Interactions
2. Generate Files
3. Help
4. Exit
════════════════════════════════════════
Choose an option (or "exit" to quit):
```

- Type the **number** of an option (menus start at `1`).
- Type `exit` in any menu to quit the CLI. Use `Back` to go to the previous menu.
- **Ctrl+C** quits right away, from any prompt and even while an action is running (exit code `130`). **Ctrl+D**, or the end of the input when answers are piped into `dim`, quits too (exit code `0`). An action stopped this way may have changed Discord without writing the new IDs in the files: a Deploy run again finds the same interactions on Discord (same name) and saves their IDs.
- An unknown choice prints `Invalid choice`.
- After an action, `Press Enter to continue...` waits before the menu is shown again.
- If an action fails, the error is printed (`❌ ...`) and the CLI keeps running.

<details>
<summary>2.0.7 and older</summary>

- A failing action stopped the whole CLI.
- Menus opened each other recursively instead of looping, and an invalid choice was not reported.
</details>

<details>
<summary>2.2.0 and older</summary>

`exit` only left the current menu (same as `Back`): quitting from a Guild menu took several `exit`. The prompt was `Choose an option:`.
</details>

<details>
<summary>2.3.1 and older</summary>

Ctrl+C did not stop the running action. The CLI stopped once the action was over, at the next question, with `❌ readline was closed` and exit code `1`.
</details>

## Menu tree

```
Main menu
├── 1. Manage Interactions
│   ├── 1. Command Manager                    slash commands
│   │   ├── 1. Global commands
│   │   │   ├── 1. List deployed commands
│   │   │   ├── 2. List local commands files
│   │   │   ├── 3. Deploy local
│   │   │   ├── 4. Update
│   │   │   ├── 5. Delete
│   │   │   ├── 6. Save deployed commands into local files
│   │   │   └── 7. Back
│   │   ├── 2. Guild commands                 asks for a guild first
│   │   │   ├── 1. List commands deployed in this guild
│   │   │   ├── 2. List all commands available in this guild (global + guild)
│   │   │   ├── 3. List local commands files for this guild
│   │   │   ├── 4. Deploy local to this guild
│   │   │   ├── 5. Add a guild commands to this guild
│   │   │   ├── 6. Update in this guild
│   │   │   ├── 7. Delete from this guild
│   │   │   ├── 8. Save this guild's commands into local files
│   │   │   ├── 9. Change guild
│   │   │   └── 10. Back
│   │   ├── 3. Commands in all guilds
│   │   │   ├── 1. List guild commands deployed per guild
│   │   │   ├── 2. Count commands per guild
│   │   │   ├── 3. Update in all their guilds
│   │   │   ├── 4. Delete from all guilds
│   │   │   └── 5. Back
│   │   └── 4. Back
│   ├── 2. ContextMenu Manager                same menus, for context menus
│   └── 3. Back
├── 2. Generate Files
│   ├── 1. Generate Slash Command Template
│   ├── 2. Generate Context Menu Template
│   └── 3. Back
├── 3. Help
└── 4. Exit
```

In the ContextMenu Manager, `commands` is replaced by `context_menu` in the labels. Each action is described in [[Managing Interactions|Managing-Interactions]] and [[Generating Interactions|Generating-Interactions]]. `Help` prints a short summary with the folder layout, the features and the links to this wiki and to the issue tracker.

<details>
<summary>2.0.7 and older</summary>

There was no Global / Guild choice. Each manager showed:

```
1. List commands
   ├── List Global commands
   ├── List Specific commands for a Guild
   ├── List commands for a Guild
   ├── Count commands per Guilds
   └── Save global commands into local file
2. Deploy local
3. Update remote     asked "y=global/n=specific", then a guild for "specific"
4. Delete remote     asked "y=global/n=specific", then a guild for "specific"
5. Back
```
</details>

## Selecting interactions

Deploy, update and delete first print a table of the interactions you can act on. The first column of the table is the **index**, starting at `0`:

```
┌─────────┬────────┬─────────┬─────────────────────┬──────────────┬───────────────────────┬──────────┐
│ (index) │ Name   │ Type    │ Description         │ Permissions  │ ID                    │ GuildID  │
├─────────┼────────┼─────────┼─────────────────────┼──────────────┼───────────────────────┼──────────┤
│ 0       │ 'ping' │ 'Slash' │ 'Check the latency' │ ''           │ '1283746501928374650' │ 'Global' │
│ 1       │ 'ban'  │ 'Slash' │ 'Ban a member'      │ 'BanMembers' │ '1283746501928374777' │ 'Global' │
└─────────┴────────┴─────────┴─────────────────────┴──────────────┴───────────────────────┴──────────┘
Enter numbers (separated by a comma), "all", or Enter to cancel:
```

| Input | Result |
|---|---|
| `0` | the interaction at index 0 |
| `0,2, 5` | several interactions, spaces are allowed |
| `all` | every interaction of the table |
| nothing (Enter), or `exit` | cancel |

- A number given twice is selected once.
- If **any** part is not a whole number (`1abc`, `1.5`, `-1`) or is out of range, the whole selection is rejected with `Invalid number` and the question is asked again.

Table columns:
- **Permissions**: permission names needed to see the interaction, empty for everyone, `Administrators only` when the bitfield is `0`.
- **ID**: Discord ID(s), `N/A` when not deployed.
- **GuildID**: `Global`, the guild IDs of a guild interaction, or `N/A`.

<details>
<summary>2.0.7 and older</summary>

Out of range numbers were silently dropped, and partially numeric input such as `1abc` or `1.5` was accepted.
</details>

<details>
<summary>2.2.0 and older</summary>

An invalid selection printed `Invalid number` and cancelled the action, and an empty answer was an invalid selection. Only `exit` cancelled.
</details>

## Seeing the details of an interaction

After every List action (Global, Guild and All guilds menus), `Numbers to see the details (separated by a comma, or Enter to go back)` lets you print everything about the interactions of the table (scope and IDs, permissions, contexts, integration types, NSFW, localizations, file, options tree). Same number syntax as above, except that `all` is not accepted and **Enter** goes back to the menu. See [[Managing Interactions|Managing-Interactions#interaction-details]].

## Selecting a guild

When you open a Guild menu or use "Change guild", the CLI fetches every guild the bot is in and prints them:

```
Guilds Selection

┌─────────┬──────────────────────┬──────────────┐
│ (index) │ Guild ID             │ Name         │
├─────────┼──────────────────────┼──────────────┤
│ 0       │ '123456789012345678' │ 'My server'  │
│ 1       │ '234567890123456789' │ 'Test server'│
└─────────┴──────────────────────┴──────────────┘

📋 2 guild(s) found

Please select a guild to continue
Enter guild index (0-1):
```

Type the index (a whole number, starting at `0`). If the bot is in no guild, `No available Guild` is printed and you stay in the current menu.

The [[generators|Generating-Interactions#guild-specific-step]] show the same table but accept **several** numbers (`0,2`), or nothing to choose the guilds later.

Guilds are fetched 200 at a time until all of them are loaded, so bots in many guilds see every guild.

<details>
<summary>2.0.7 and older</summary>

- Only the first 200 guilds were fetched.
- Partially numeric indexes were accepted.
</details>

## Yes / no prompts

Every yes / no question ends with `(y/n)`. Answer `y`, `yes`, `n` or `no`, in any case. Anything else is asked again.

<details>
<summary>2.0.7 and older</summary>

`Y` and `YES` in upper case were accepted but read as "no".
</details>

<details>
<summary>2.2.0 and older</summary>

Some questions had no `(y/n)` hint (`Autocomplete ?`, `Add Choices (25 max) ?`, `Another choice ?`), and `Other option ?` is now `Another option?`.
</details>

Next: [[Interaction Files|Interaction-Files]]
