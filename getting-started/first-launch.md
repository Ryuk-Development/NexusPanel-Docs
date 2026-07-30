# First Launch & Admin Credentials

The first time NexusPanel starts, it:

- creates its configuration folder, `plugins/NexusPanel/` (including `config.yml`);
- automatically creates an administrator account, since none exists yet;
- **prints the generated password once**, in your server console:

```
======================================================================
No administrator account found. Created one:
  username: admin
  password: <randomly generated password>
Change this password after logging in. This message will not be shown again.
======================================================================
```

{% hint style="warning" %}
This message is only shown once. Write this password down immediately. It remains readable afterwards in your server's log files (`logs/latest.log` and its rotated archives) — restrict access to those files if that's a concern for your setup.
{% endhint %}

Log in with `admin` and this password. **Changing your password is required on first login** — no other page of the panel is accessible until you do (only the login, logout, and change-password screens remain available).

Next: [Configuration](configuration.md)
