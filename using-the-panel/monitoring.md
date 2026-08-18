# Monitoring

The Dashboard shows your server's vital signs live, but doesn't keep a history. Monitoring does — it charts the same metrics over time, so you can spot trends and go back to see what your server was doing at a specific moment.

## Time range

Three buttons let you switch between the last **1 hour**, **24 hours**, and **7 days**. NexusPanel keeps 7 days of history — anything older is automatically discarded, a sample being taken about once a minute.

## Charts

- **TPS (1 minute average)** — ticks per second. 20 is the target; a sustained drop below that means your server is struggling to keep up.
- **MSPT** — average milliseconds per server tick.
- **Memory** — how much of your allocated JVM memory was in use.
- **CPU** — your server process's CPU usage.

Hover over any point on a chart to see its exact value and timestamp.
