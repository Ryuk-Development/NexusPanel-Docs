# Player Profile

Click any player from the [Players](README.md) page to open their profile. The profile is organized into tabs, and some tabs only show information while the player is online.

If your account has permission and the player is online, a **Spectate** button in the header lets you jump into spectator mode following that player directly, without leaving your own game session's state behind — NexusPanel restores you to exactly where you were afterward, even if the server restarts while you're spectating.

## General

- **Identity** — when they first played, when they were last seen, total play time, and every username they've been known by (useful if a player has changed their Minecraft name).
- **Sessions** — session count, average, longest, and (if they're online) current session length, plus their current and past IP addresses if available.
- **Location** *(online only)* — current world, biome, coordinates, game mode, and ping.
- **Live State** *(online only)* — health, food, remaining air, XP level and progress, active potion effects, main hand, and current movement state (flying, sprinting, sneaking, swimming, gliding, sleeping).
- **Combat** *(shown only while the player is actively in combat)* — opponent type, whether it's PvP, and the last exchange of damage.

## Stats

- **Activity** — a full-year heatmap of the player's activity.
- **Statistics** — a table of their in-game statistics.
- **Progress** — their last death, and (while online) advancement completion and discovered recipes.

## Inventory

A read-only view of the player's inventory and Ender Chest, available only while they're online. Use the Refresh button to pull the latest contents without leaving the page.

## Actions

Administrative actions you can take on this player — messaging, healing, teleporting, kicking, and more — grouped by risk level. Actions available here depend entirely on your account's permissions.

{% hint style="warning" %}
Higher-risk actions require an explicit confirmation step before they run, and irreversible actions are clearly marked as such. If the target player is linked to another NexusPanel account, or to your own, you'll see an extra warning before confirming.
{% endhint %}

Actions are only available while the player is online.

## Watch

Subscribe to notifications for this specific player — get notified when they join, leave, change worlds, die, start a PvP fight, or change their username. See [Notifications](../notifications.md) for where these alerts show up.

## Intelligence

If your account has the relevant permission, this tab shows the Player Intelligence Center — a summary of behavioral signals for this player, built entirely from real activity already tracked elsewhere in the panel.

Next: [Audit Log](../audit-log.md)
