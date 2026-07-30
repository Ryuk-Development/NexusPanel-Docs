# Console

The Console page streams your server's log in real time, directly in your browser, and lets you run server commands without needing direct access to the machine running your server.

## Live log

The log updates automatically as new lines are produced by your server. A connection indicator ("Live" or "Connecting") shows whether the stream is currently active.

The log follows new output automatically as long as you're already at the bottom of the page. If you scroll up to read earlier history, NexusPanel stops auto-scrolling so it doesn't pull you away mid-read — a "Back to bottom" button appears so you can jump back to live output whenever you're ready.

A running count of warnings and errors seen in the current session is shown above the log, so you can spot trouble without having to scan the whole history.

## Running commands

If your account has permission to execute console commands, a command box is available at the bottom of the page. Commands you run here execute exactly as if typed directly into your server's console.

{% hint style="info" %}
Every command executed from the Console is recorded in the [Audit Log](audit-log.md), along with who ran it.
{% endhint %}

Next: [Players](players/README.md)
