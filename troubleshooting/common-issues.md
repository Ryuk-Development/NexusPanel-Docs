# Common Issues

## The panel isn't reachable from outside your server

Check, in this order:

1. **Did the plugin actually start?** Look for `NexusPanel web panel started on http://...` in your server console or logs. If it's missing, something went wrong during startup — check the lines just before it for an error.
2. **Is `host` set to `0.0.0.0`** in `config.yml`? A value of `127.0.0.1` restricts the panel to the local machine only, no matter what port your host has opened.
3. **Is the port actually allocated on your host's side?** This is the most common cause on managed Minecraft hosting: the plugin can be listening correctly inside your server while still being unreachable from outside, if the port hasn't been explicitly allocated in your host's control panel (see [Installation](../getting-started/installation.md)). The port in your browser must match the one allocated on your host and the one in `config.yml`.
4. **Firewall** (VPS/dedicated servers only — not applicable on managed hosting, where the firewall is handled for you): make sure no local rule (`ufw`, `firewalld`, Windows Firewall) is blocking the port.
5. **The address you're using**: double-check the IP/domain and port match your configuration exactly (or your `public-url` if you've set one).

## The panel loads but shows an error or a blank page

Open your browser's developer console (F12) and look for a network or Content-Security-Policy error. This is almost always caused by a misconfigured reverse proxy — missing headers for the Console page's WebSocket connection is the most frequent cause. See [Installation](../getting-started/installation.md) for the required Nginx headers.

## The File Manager says "No root configured"

This is expected on a fresh install — no folder is exposed until you explicitly configure one. See [Configuration: File Manager roots](../getting-started/configuration.md#file-manager-roots) for the exact `config.yml` syntax. A common mistake: `config.yml` ships with `roots: {}` and a commented-out example below it — commented lines (starting with `#`) are ignored, so you need to replace `roots: {}` with real, uncommented entries, then restart your server.

## Lost the administrator password

The password generated on first launch is only ever shown once (see [First Launch & Admin Credentials](../getting-started/first-launch.md)), but it stays readable afterwards in `logs/latest.log` and its rotated archives, as long as your server hasn't already purged them through normal log rotation.
