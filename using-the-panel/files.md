# File Manager

The File Manager lets you browse, edit, and manage files on your server directly from your browser — no FTP/SFTP client required.

{% hint style="warning" %}
By default, the File Manager exposes **nothing** — this is intentional, secure-by-default behavior. An administrator must explicitly configure at least one **root** (a folder the panel is allowed to access) before this page shows anything. See [Configuration](../getting-started/configuration.md#file-manager-roots) if you see "No root configured."
{% endhint %}

## Roots

A root is a named folder on your server that you've chosen to expose to the File Manager — for example, your `plugins` folder, or your entire server directory. Each root can be marked read-only or writable independently, and NexusPanel's own data folder is never accessible through any root, even if a root you configure happens to contain it.

If more than one root is configured, a dropdown lets you switch between them.

## Browsing and searching

Navigate folders with the breadcrumb trail at the top, or search by file name within the current root. A **Quick access** panel keeps track of your favorites and recently-opened files across sessions, for one-click access to the configs you edit most.

## Editing

Opening a text file (`.yml`, `.yaml`, `.json`, `.properties`, `.txt`, `.log`, `.conf`, `.toml` by default) opens it in a built-in code editor. YAML, JSON, and TOML files are validated as you save — an invalid file is refused with a clear error pointing at the problem, so you can't accidentally save a config that would break your server.

Every save automatically keeps a version of what it replaced. A **version history** panel lets you compare any past version against the current one with a visual diff, and restore it in one click if needed.

## Uploading, renaming, and moving

Files can be uploaded (with a real progress bar for larger files), renamed, or moved within the same root. Uploading or moving something onto a name that already exists is always refused rather than silently overwritten.

## Deleting

Deleting a file moves it to a **trash**, never straight to permanent deletion. From the trash, you can restore a file back to its original location, or permanently purge it. Trashed items are also purged automatically after a configurable retention period (30 days by default).

## Installing a plugin (`.jar` upload)

{% hint style="danger" %}
This feature is reserved for the **Owner** account, and is turned off by default. A plugin `.jar` file is executable code that will run with full access to your server — treat it with the same caution you would a plugin from any other source.
{% endhint %}

If enabled (see [Configuration](../getting-started/configuration.md#file-manager-roots)) and you're logged in as the Owner, a dedicated **Upload a plugin (.jar)** card appears on this page. Selecting a file always asks for explicit confirmation before anything is sent — nothing uploads by accident.

A few things to know:

- The plugin is checked before anything is written to disk. An invalid or corrupted `.jar` is rejected immediately.
- It **never** overwrites an existing plugin. If a plugin with the same file name, or declaring the same plugin name internally, is already installed, the upload is refused rather than replacing it.
- It does **not** load automatically. Like any plugin you install manually, it only takes effect the next time you restart your server.
- On success, you'll see the plugin's name, version, and the exact file name it was saved as.

Updating or replacing an already-installed plugin this way isn't supported yet — remove the old version through your regular file access first if you need to replace one.
