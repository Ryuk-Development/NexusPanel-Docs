# Dashboard

The Dashboard is the first page you see after logging in. It gives you an at-a-glance view of your server's health, quick access to your most common tasks, and a feed of recent administrative activity.

## Server status

At the top of the page, a pulsing indicator shows whether your server is online or unreachable, alongside how long it's been running. A short message summarizes overall health based on your server's TPS (ticks per second) — "running smoothly", "a little degraded", or "struggling", depending on how close your server is to keeping up with the game's 20 TPS target.

## Quick Actions

A row of shortcuts to the pages you'll use most often — **Open Console**, **View Players**, **Create User**, and **View Audit**. Each shortcut only appears if your account has permission to use it.

## Metrics

Four cards show your server's live vital signs, refreshed automatically every few seconds:

- **TPS (1 minute average)** — flagged as Stable, Degraded, or Critical depending on how far it's dropped below 20.
- **MSPT** — average milliseconds per server tick over the last minute.
- **Players** — how many players are currently online, out of your configured maximum.
- **Memory** — how much of your allocated JVM memory is currently in use.

## Server Details

A compact grid with your server's CPU usage, maximum allocated memory, uptime, Minecraft version, and Paper build version.

## Recent Activity

If your account has permission to view the [Audit Log](audit-log.md), the Dashboard also shows the five most recent administrative actions taken on your server — who did what, and when — with a link to see the full log.

Next: [Console](console.md)
