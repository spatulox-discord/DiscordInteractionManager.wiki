# Scopes and Permissions

## Scopes

Every [[interaction file|Interaction-Files]] has a `command_scope`:

| Scope | Visible in | Deployed with | `id` |
|---|---|---|---|
| `global` | every guild the bot is in, and DMs/user installs depending on `contexts` and `integration_types` | one creation for the whole application | a string |
| `guild` | only the listed guilds | one creation per guild | `{ "<guildId>": "<commandId>" \| null }` |

Guild interactions are handy to test a command on one server, or to give a command to some servers only. One guild file can target many guilds.

### Adding a guild to a guild interaction

Open the Guild menu of the new guild and use [[Add a guild ... to this guild|Managing-Interactions#adding-a-guild-interaction-to-another-guild]]: the interaction is created there and the guild is added to the file with its ID.

You can also edit the file: add the guild with `null`, then open the Guild menu of that guild and run [[Deploy local to this guild|Managing-Interactions#deploy]]:

```json
"id": {
  "123456789012345678": "1283746501928374999",
  "345678901234567890": null
}
```

Only the new guild is deployed, the existing guilds are not touched.

### Removing a guild from a guild interaction

1. Guild menu of that guild > `Delete from this guild` > select the interaction. The guild is set back to `null` in the file.
2. Remove the guild key from `id`, otherwise the next Deploy creates the interaction again in that guild.

### Changing the scope

An update cannot move an interaction from global to guild or the opposite: global and guild interactions are different objects on Discord, with different IDs. To change the scope:

1. Delete the interaction on Discord: `Delete` in the Global menu, or `Delete from all guilds` in the All guilds menu for a guild interaction. Its IDs are removed from the file.
2. Edit the file:
   - to global: `"command_scope": "global"` and remove `id`,
   - to guild: `"command_scope": "guild"` and `"id": { "<guildId>": null }`.
3. Deploy it with `Deploy local` in the Global menu, or `Deploy local to this guild` in the Guild menu of each guild.

> **Warning:** the interaction gets a new ID, so the permission settings made by server admins on the old one are lost. See [Server permission overrides](#server-permission-overrides).

## Permissions

`default_member_permissions` tells Discord which permissions a member needs to **see and use** the interaction. Server admins can still change it in the server settings (Integrations).

The CLI lets you write the permissions by name in `default_member_permissions_string`:

```json
"default_member_permissions_string": ["BanMembers", "KickMembers"]
```

The names are the keys of `PermissionFlagsBits` from `discord-api-types` (the same as discord.js): `Administrator`, `BanMembers`, `ManageMessages`, `ManageGuild`... The member needs **all** listed permissions.

### How the value sent to Discord is computed

| `default_member_permissions_string` | `default_member_permissions` | Sent to Discord |
|---|---|---|
| non empty list | anything | bitfield of the listed names |
| empty list `[]` | absent, `null`, or not `"0"` | `null` (everyone) |
| empty list `[]` | `"0"` | `"0"` (administrators only) |
| absent | a bitfield | that bitfield |
| absent | absent or `null` | `null` (everyone) |

- The names list wins over the bitfield. When the list is used, the file's `default_member_permissions` is updated to the value sent.
- An empty list opens the interaction to everyone, even if the file has a bitfield. Deploy and update warn about it before sending:
  ```
  [WARN] ban: "default_member_permissions_string" is empty, so everyone can use it and "default_member_permissions" (4) is cleared. Remove the empty list to use this bitfield
  ```
  To use the bitfield, remove `default_member_permissions_string` from the file.
- "Save ... into local files" only writes `default_member_permissions_string` when the interaction has permissions, so the bitfield of a saved interaction usable by everyone can be edited directly.
- An unknown name makes the file invalid: it is reported with `Unknown permission in 'default_member_permissions_string': "<name>"` and skipped until you fix the spelling (names are case sensitive).
- The listings show the resolved permissions, or `Administrators only` for `0`.

<details>
<summary>2.2.0 and older</summary>

An unknown name printed `Unknow permission in default_member_permissions: <name>` and was ignored. **If no name was known, the bitfield was `0`, which means administrators only**: a typo could hide the interaction from everybody but the administrators.
</details>

<details>
<summary>2.3.1 and older</summary>

Interactions saved from Discord without permission got `"default_member_permissions_string": []`. Setting `default_member_permissions` in such a file had no effect: the empty list won, the interaction was deployed for **everyone**, and the bitfield was cleared from the file, without any warning.
</details>

### Permissions added recently by Discord

The permission names come from the installed version of `discord-api-types`. When Discord adds a permission, older versions have no name for it. For an interaction using such a permission:

- "Save ... into local files" writes only the bitfield (`default_member_permissions`), without `default_member_permissions_string`, since the names would lose that permission. Deploy and update then send the bitfield as it is.
- The listings and the details show it as `Unknown (<bit>)`, next to the known names.

To use it in your own files, write the bitfield in `default_member_permissions`, or update the package to get its name.

<details>
<summary>2.2.0 and older</summary>

The saved names dropped the unknown permission. Since the names win over the bitfield, updating the interaction removed that permission from Discord, and when it was the only one, the interaction became usable by **everyone**. The listings did not show it either.
</details>

### Server permission overrides

`default_member_permissions` is only the **default**. In each server, admins can override it in **Server Settings > Integrations > your bot**: allow or deny the interaction for some roles, members or channels.

Discord stores these overrides **per interaction ID**, not per name. When an interaction is deleted and created again, it gets a new ID, even with the same name: for Discord it is a new interaction, and the overrides set by the admins no longer apply to it. Every server is back to `default_member_permissions`, and the admins have to configure it again.

This happens when you:
- delete an interaction and deploy it again,
- [change its scope](#changing-the-scope) (a global interaction and a guild interaction are two different interactions, even with the same name),
- move it to another bot or application.

It does not happen when you:
- **update** the interaction (`Update`): the ID stays the same, even if you rename it or change its options,
- deploy a file whose name is still used by an existing interaction of the same type and scope: Discord updates that interaction and keeps its ID.

To change an interaction without losing the overrides, use `Update`, never delete and deploy again.

### Administrators only

A bitfield of `"0"` hides the interaction from everybody except administrators. Names cannot express it (an empty list means everyone), so write:

```json
"default_member_permissions": "0"
```

and remove `default_member_permissions_string`, or leave it empty.

<details>
<summary>2.0.7 and older</summary>

Administrators only interactions saved from Discord got an empty `default_member_permissions_string`, and became public once deployed or updated again, because the empty list won over `"0"`. Fixed in 2.1.0.
</details>

### Without `default_member_permissions_string`

You can also write the bitfield yourself. To get it, open the [Discord Developer Portal](https://discord.com/developers/applications/), select any application, go to the **Bot** tab, check the permissions under **Bot Permissions**, and copy the **Permissions Integer** into `default_member_permissions`.

See Discord's [permissions documentation](https://docs.discord.com/developers/topics/permissions) for the list of flags.

<details>
<summary>2.0.7 and older</summary>

- Deprecated permission aliases (such as `ManageEmojisAndStickers`) were listed twice in the generator and in the listings.
- 1.0.20 and older: a command without permissions failed to deploy, and the permission list was not checked to be a list (fixed in 1.0.21).
</details>

Next: [[Dev Mode|Dev-Mode]]
