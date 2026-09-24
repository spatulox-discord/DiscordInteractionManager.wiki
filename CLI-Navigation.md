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
Choose an option:
```

- Type the **number** of an option (menus start at `1`).
- Type `exit` to leave the current menu (same as `Back`). In the main menu, it closes the CLI.
- An unknown choice prints `Invalid choice`.
- After an action, `Press Enter to continue...` waits before the menu is shown again.
- If an action fails, the error is printed (`❌ ...`) and the CLI keeps running.

<details>
<summary>2.0.7 and older</summary>

- A failing action stopped the whole CLI.
- Menus opened each other recursively instead of looping, and an invalid choice was not reported.
</details>

## Menu tree

```
Main menu
├── 1. Manage Interactions
│   ├── 1. Command Manager            slash commands
│   │   ├── 1. List commands
│   │   │   ├── 1. List Global commands
│   │   │   ├── 2. List Specific commands for a Guild
│   │   │   ├── 3. List commands for a Guild
│   │   │   ├── 4. Count commands per Guilds
│   │   │   ├── 5. Save global commands into local file
│   │   │   └── 6. Back
│   │   ├── 2. Deploy local
│   │   ├── 3. Update remote
│   │   ├── 4. Delete remote
│   │   └── 5. Back
│   ├── 2. ContextMenu Manager        same menus, for context menus
│   └── 3. Back
├── 2. Generate Files
│   ├── 1. Generate Slash Command Template
│   ├── 2. Generate Context Menu Template
│   └── 3. Back
├── 3. Help
└── 4. Exit
```

Each action is described in [[Managing Interactions|Managing-Interactions]] and [[Generating Interactions|Generating-Interactions]]. `Help` prints a short summary with the folder layout and the links to this wiki and to the issue tracker.

## Selecting interactions

Deploy, update and delete first print a table of the interactions you can act on. The first column of the table is the **index**, starting at `0`:

```
┌─────────┬────────┬─────────┬─────────────────────┬──────────────┬───────────────────────┬──────────┐
│ (index) │ Nom    │ Type    │ Description         │ Permissions  │ ID                    │ GuildID  │
├─────────┼────────┼─────────┼─────────────────────┼──────────────┼───────────────────────┼──────────┤
│ 0       │ 'ping' │ 'Slash' │ 'Check the latency' │ ''           │ '1283746501928374650' │ 'Global' │
│ 1       │ 'ban'  │ 'Slash' │ 'Ban a member'      │ 'BanMembers' │ '1283746501928374777' │ 'Global' │
└─────────┴────────┴─────────┴─────────────────────┴──────────────┴───────────────────────┴──────────┘
Enter numbers (separated by a comma, or "all" or "exit"):
```

| Input | Result |
|---|---|
| `0` | the interaction at index 0 |
| `0,2, 5` | several interactions, spaces are allowed |
| `all` | every interaction of the table |
| `exit` | cancel |

- A number given twice is selected once.
- If **any** part is not a whole number (`1abc`, `1.5`, `-1`) or is out of range, the whole selection is rejected with `Invalid number` and nothing is done.

Table columns:
- **Permissions**: permission names needed to see the interaction, empty for everyone, `Administrators only` when the bitfield is `0`.
- **ID**: Discord ID(s), `N/A` when not deployed.
- **GuildID**: `Global`, the guild IDs of a guild interaction, or `N/A`.

<details>
<summary>2.0.7 and older</summary>

Out of range numbers were silently dropped, and partially numeric input such as `1abc` or `1.5` was accepted.
</details>

## Selecting a guild

When an action needs a guild, the CLI fetches every guild the bot is in and prints them:

```
Guilds Selection

┌─────────┬──────────────────────┬──────────────┐
│ (index) │ Guild ID             │ Nom          │
├─────────┼──────────────────────┼──────────────┤
│ 0       │ '123456789012345678' │ 'My server'  │
│ 1       │ '234567890123456789' │ 'Test server'│
└─────────┴──────────────────────┴──────────────┘

📋 2 guild(s) found

Please select a guild to continue
Enter guild index (0-1):
```

Type the index (a whole number, starting at `0`). If the bot is in no guild, `No available Guild` is printed and the action stops.

Guilds are fetched 200 at a time until all of them are loaded, so bots in many guilds see every guild.

<details>
<summary>2.0.7 and older</summary>

- Only the first 200 guilds were fetched.
- Partially numeric indexes were accepted.
</details>

## Yes / no prompts

`y`, `yes`, `n`, `no`, in any case. Anything else is asked again.

<details>
<summary>2.0.7 and older</summary>

`Y` and `YES` in upper case were accepted but read as "no".
</details>

Next: [[Interaction Files|Interaction-Files]]
