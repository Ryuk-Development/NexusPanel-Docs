# Backups

NexusPanel can create local backups of your server — on demand, or automatically on a schedule you control.

## What's included

A backup captures your world folders and the configuration files that matter — your plugins' config files and your server's own configuration (`server.properties`, `bukkit.yml`, `spigot.yml`, and similar). It deliberately leaves out your plugin `.jar` files, logs, and cache — those aren't needed to restore your server's actual state, and skipping them keeps backups smaller.

{% hint style="info" %}
Backups are stored locally on your server, inside `plugins/NexusPanel/backups/`. NexusPanel doesn't upload them anywhere.
{% endhint %}

## Creating a backup

If your account has permission, a **Create Backup** button starts a new backup immediately. Creating a backup briefly pauses your server's own automatic saving while it captures a consistent snapshot of your worlds — this is expected and doesn't affect players.

If there isn't enough free disk space to safely fit the backup, NexusPanel refuses to start it and shows a clear message explaining why — nothing is created, and your server is otherwise unaffected. Only one backup (manual or automatic) can run at a time; trying to start a second one while the first is still going is refused the same way.

Once running, a backup shows one of three statuses:

- **In progress** — still being created. The page updates automatically until it finishes.
- **Completed** — ready to download.
- **Failed** — an unexpected error occurred while it was being created (rare — for example, an interrupted disk write). A failed backup never counts as a usable one, and NexusPanel never leaves a partial file behind.

## Automatic backups

If your account has permission, an **Automatic backups** section lets you turn scheduled backups on or off and set how often they run, in hours. Once enabled, the panel shows when the next automatic backup is expected to run.

Automatic backups follow the exact same process as a manual one — same content, same safety checks — and are clearly labeled **Automatic** in the list, distinct from the **Manual** ones you trigger yourself.

## Downloading and deleting

If your account has permission, each completed backup can be downloaded as a `.zip` archive, or deleted. Deleting asks for confirmation first, and a backup that's still in progress can't be deleted until it finishes.

## Rotation

NexusPanel automatically keeps a limited number of backups (5 by default) and removes the oldest ones once that limit is exceeded — manual and automatic backups count toward the same limit together. A backup that's still in progress is never removed.

{% hint style="warning" %}
NexusPanel doesn't restore a backup for you. Download the archive, then restore it manually with your server stopped — a running server can't safely have its own world files replaced out from under it. This is intentional: it avoids the far bigger risk of a plugin corrupting a world it's currently reading from and writing to.
{% endhint %}
