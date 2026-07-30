# Installation on a VPS

Installing on a VPS or dedicated server works the same way as on managed hosting, but gives you full control over the machine — including the ability to add a reverse proxy for HTTPS. NexusPanel never manages TLS certificates itself.

### Requirements

- Paper 26.1 or later
- Java 25 or later

### Steps

1. Download `NexusPanel-<version>.jar`.
2. Upload it to the `plugins/` folder of your server.
3. Start (or restart) your server.
4. Open port `7270` (or your configured port) in your firewall (`ufw`, `firewalld`, or your cloud provider's security group).
5. Open `http://<your server's IP>:7270` in your browser to confirm the panel is reachable, then continue below to set up HTTPS.

## Setting up HTTPS with a reverse proxy

### Caddy (recommended — simplest, automatic Let's Encrypt certificate)

```
panel.yourdomain.com {
    reverse_proxy 127.0.0.1:7270
}
```

### Nginx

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
