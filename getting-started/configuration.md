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

## File Manager roots

The [File Manager](../using-the-panel/files.md) exposes **no folders by default** — secure by default, nothing is reachable until you explicitly opt a folder in. If the File Manager page shows "No root configured," this is why.

```yaml
files:
  roots:
    plugins:
      path: "plugins"
      writable: true
    server-config:
      path: "."
      writable: false
```

| Field | What it does |
|---|---|
| The key (`plugins`, `server-config`, ...) | The name shown in the File Manager's root selector — pick anything descriptive |
| `path` | The real folder on your server, relative to your server's own directory (`.` means the whole server folder) |
| `writable` | Whether editing, uploading, renaming, and deleting are allowed in this root. `false` makes it read-only |

{% hint style="warning" %}
`roots: {}` (empty braces) means no root is configured — the commented-out example already in your `config.yml` is inactive documentation, not a working default. You need to replace it with real, uncommented YAML like the example above.
{% endhint %}

To allow uploading plugin `.jar` files (Owner account only — see [File Manager](../using-the-panel/files.md#installing-a-plugin-jar-upload)):

```yaml
files:
  jar-upload:
    enabled: true
    max-size-mb: 100
```

Any change to `config.yml` requires a server restart to take effect.

Next: [Dashboard](../using-the-panel/dashboard.md)
