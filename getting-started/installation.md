# Installation

### Requirements

- Paper 26.1 or later
- Java 25 or later (already configured for you on most managed hosts)

### Steps

1. Download `NexusPanel-<version>.jar`.
2. Upload it to the `plugins/` folder of your server, like any other plugin.
3. Start (or restart) your server.

What's left depends on how your server is hosted — pick the section below that matches your setup.

## On standard Minecraft hosting

Shockbyte, PebbleHost, BisectHosting, Apex Hosting, or similar managed hosting. No extra configuration is needed; NexusPanel works out of the box once you open a port.

Open the panel's port (`7270` by default) from your host's control panel. Most hosts already support this for similar plugins (e.g. DynMap):

- **Shockbyte**: look for "Generate Additional Ports for Plugins".
- **PebbleHost**: the "Additional Ports" section.
- **BisectHosting** (Starbase panel): allocate a port from the panel.
- **Apex Hosting** (Multicraft panel): plugin port management.
- **Pterodactyl-based hosts** (many smaller or regional providers): look for a "Network" or "Allocations" section. You must add the port as an explicit allocation for your server — without it, external connections are rejected even though the plugin is running correctly inside your server.

Then open `http://<your server's IP or domain>:7270` in your browser.

{% hint style="warning" %}
Aternos and similar free hosts do not allow third-party plugins at all, regardless of network configuration — NexusPanel cannot run there.
{% endhint %}

{% hint style="info" %}
Without a reverse proxy — not usually available on this type of hosting — the panel is served over plain HTTP. See "On a VPS" below if you need HTTPS.
{% endhint %}

## On a VPS

A VPS or dedicated server gives you full control over the machine, including the ability to add a reverse proxy for HTTPS. NexusPanel never manages TLS certificates itself.

Open port `7270` (or your configured port) in your firewall (`ufw`, `firewalld`, or your cloud provider's security group), then open `http://<your server's IP>:7270` in your browser to confirm the panel is reachable before continuing below.

### Setting up HTTPS with a reverse proxy

#### Caddy (recommended — simplest, automatic Let's Encrypt certificate)

```
panel.yourdomain.com {
    reverse_proxy 127.0.0.1:7270
}
```

#### Nginx

```nginx
server {
    listen 443 ssl;
    server_name panel.yourdomain.com;

    ssl_certificate     /etc/letsencrypt/live/panel.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:7270;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # NexusPanel's Console page uses an authenticated WebSocket - these two headers
    # are required for it to connect through Nginx.
    location /ws/ {
        proxy_pass http://127.0.0.1:7270;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

(Obtain a certificate beforehand with `certbot`, or any other ACME client.)

{% hint style="info" %}
If NexusPanel runs on the same machine as your reverse proxy, restrict it to local-only access in `config.yml`, so it's never reachable directly over plain HTTP:

```yaml
web:
  host: 127.0.0.1
  port: 7270
  public-url: "https://panel.yourdomain.com"
```
{% endhint %}

Next: [First Launch & Admin Credentials](first-launch.md)
