# Dev Mode

The CLI writes the Discord IDs into your files, and uses them to update and delete. If you use the same files with a **dev bot** and a **prod bot**, the dev deployment overwrites the prod IDs: the prod interactions can no longer be updated or deleted from the files, and deploying again creates new ones.

The dev mode keeps two separate sets of files.

## Enable it

```env
DISCORD_BOT_TOKEN=your-dev-bot-token
DISCORD_BOT_DEV=true
```

`true` or `1` (any case) enables it. Any other value, or no variable, disables it.

## What changes

Every folder gets a `_dev` suffix:

| Normal | Dev mode |
|---|---|
| `handlers/commands/` | `handlers/commands_dev/` |
| `handlers/context_menu/` | `handlers/context_menu_dev/` |
| `handlers/generated_commands/` | `handlers/generated_commands_dev/` |
| `handlers/generated_context_menu/` | `handlers/generated_context_menu_dev/` |

Everything else is the same: the generators, listings, deploy, update and delete read and write the `_dev` folders only.

## Suggested workflow

1. Use a separate bot (and token) for development, for example in a `.env` used only on your machine.
2. Create and change interactions in `commands_dev/` and `context_menu_dev/`, deploy and update them on the dev bot.
3. When they are ready, copy the files to `commands/` / `context_menu/`, **without their `id`** (remove it for global files, set every guild to `null` for guild files, and use the prod guild IDs).
4. Deploy them with the prod token and `DISCORD_BOT_DEV` off.

Never copy IDs between the two sets: an ID only exists for the bot that created it.

<details>
<summary>2.0.7 and older</summary>

- 1.0.16 to 2.0.7: **any value** enabled the dev mode, including `DISCORD_BOT_DEV=false`. Remove the variable (or upgrade) to use the normal folders.
- 1.0.15: the dev mode was added, and the variable was required.
</details>
