# Configuration

NexusPanel's configuration file lives at `plugins/NexusPanel/config.yml`:

```yaml
web:
  host: 0.0.0.0
  port: 7270
  # public-url: "https://panel.yourdomain.com"
```

| Field | What it does | Default | Change it if... |
|---|---|---|---|
| `host` | The network address the panel listens on | `0.0.0.0` (all interfaces) | You want to restrict the panel to the local machine only (typically: a VPS running its own reverse proxy on the same machine) |
| `port` | The panel's TCP port | `7270` | This port is already used by another service on your machine |
| `public-url` | The panel's real public URL, shown in-game by `/nexus` | Not set (URL not shown) | You're exposing the panel through a domain name or a reverse proxy |

{% hint style="info" %}
If you set `public-url`, it must be the address you actually type into your browser (`http://` or `https://` required) — never just `host`/`port` copied as-is, since those describe where the panel listens, which is often different from the address it's reachable at from the outside.
{% endhint %}

Any change to `config.yml` requires a server restart to take effect.

Next: [Dashboard](../using-the-panel/dashboard.md)
