# Installation on Standard Minecraft Hosting

This is the most common setup — Shockbyte, PebbleHost, BisectHosting, Apex Hosting, or similar managed Minecraft hosting. No extra configuration is needed; NexusPanel works out of the box once you open a port.

### Requirements

- Paper 26.1 or later
- Java 25 or later (already configured for you on most managed hosts)

### Steps

1. Download `NexusPanel-<version>.jar`.
2. Upload it to the `plugins/` folder of your server, like any other plugin.
3. Start (or restart) your server.
4. Open the panel's port (`7270` by default) from your host's control panel. Most hosts already support this for similar plugins (e.g. DynMap):
   - **Shockbyte**: look for "Generate Additional Ports for Plugins".
   - **PebbleHost**: the "Additional Ports" section.
   - **BisectHosting** (Starbase panel): allocate a port from the panel.
   - **Apex Hosting** (Multicraft panel): plugin port management.
   - **Pterodactyl-based hosts** (many smaller or regional providers): look for a "Network" or "Allocations" section. You must add the port as an explicit allocation for your server — without it, external connections are rejected even though the plugin is running correctly inside your server.
5. Open `http://<your server's IP or domain>:7270` in your browser.

{% hint style="warning" %}
Aternos and similar free hosts do not allow third-party plugins at all, regardless of network configuration — NexusPanel cannot run there.
{% endhint %}

{% hint style="info" %}
Without a reverse proxy — not usually available on this type of hosting — the panel is served over plain HTTP. See [Installation on a VPS](installation-vps.md) if you need HTTPS.
{% endhint %}

Next: [First Launch & Admin Credentials](first-launch.md)
