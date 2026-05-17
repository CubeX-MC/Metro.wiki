**English** | [中文](Permissions-zh)

# Permission Reference

## Standard Permissions

| Permission | Default | Description |
| :--- | :--- | :--- |
| `metro.admin` | OP | Access all admin commands (includes `metro.tp` as child) |
| `metro.use` | Everyone | Use the subway system (right-click rail to board) |
| `metro.gui` | Everyone | Open `/m gui` |
| `metro.tp` | false | Teleport to stops via command and GUI |
| `metro.line.create` | false | Create new lines |
| `metro.stop.create` | false | Create new stops |
| `metro.portal.create` | false | Create minecart portals |

## Per-Element Trust & Ownership

Each line, stop, and portal has its own **owner** and a list of **trusted administrators**.

### Owner
- Set automatically to the creator when the element is created.
- Can be transferred with the `owner` subcommand.
- Has full control over the element (delete, config, trust/untrust).

### Trusted Administrators
- Added/removed with `trust`/`untrust` subcommands.
- Can manage the element but cannot transfer ownership or delete it (depending on implementation).

### Commands
- `/m line trust <line_id> <player>`
- `/m line untrust <line_id> <player>`
- `/m line owner <line_id> <player>`
- `/m stop trust <stop_id> <player>`
- `/m stop untrust <stop_id> <player>`
- `/m stop owner <stop_id> <player>`
- `/m portal trust <portal_id> <player>`
- `/m portal untrust <portal_id> <player>`
- `/m portal owner <portal_id> <player>`

### Server-Owned Elements

Elements created by older plugin versions (before the ownership system was introduced) have no owner or trusted administrators. These are considered **server-owned** and can only be managed by players with `metro.admin` or OP.

## Stop Line Linking

Stops can restrict which lines may use them via the link whitelist:

- `/m stop link allow <stop_id> <line_id>` — Allow a line to use this stop
- `/m stop link deny <stop_id> <line_id>` — Remove a line from the whitelist

When a whitelist is non-empty, only whitelisted lines can add this stop to their route. An empty whitelist means any line can use the stop (open access).
