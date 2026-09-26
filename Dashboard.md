# Dashboard

The dashboard is what you land on after logging in and picking a server. It's a read-only overview — nothing here changes your TeamSpeak server, it only reports on it — so every role, down to Viewer, can see it for the servers they're assigned.

## What it shows

- **Online users** against the server's slot limit, and **channel count**, **uptime**, and **server version / platform** — the same figures `serverinfo` reports, refreshed every 10 seconds.
- **Ping** — see [what "ping" actually measures](#what-ping-actually-measures) below; it's real network reachability, not the number TeamSpeak calls "ping".
- **Bandwidth** — incoming and outgoing bytes per second, as a chart of [the last 20 minutes](#the-20-minute-history).
- **Server capacity**, the enabled **bot flows** for this server, and a shortcut to manage embeddable **widgets**.

## The 20-minute history

The bandwidth chart and the small ping graph always show the **last 20 minutes the moment you open the page** — they don't start empty and fill in while you watch.

That's because the backend measures every *running* virtual server continuously, on its own, from the moment it starts — whether or not anyone has a dashboard open. It takes a sample every 30 seconds, re-checks every couple of minutes which virtual servers are actually online (so one you start later is picked up without restarting the backend), and stores the samples in its database. Because they're in the database and not just in memory, the history is still there right after a backend restart or a deployment, instead of being wiped every time the container restarts.

The window is exactly 20 minutes: older samples are pruned as new ones arrive, so this never grows into a long-term archive. At a 30-second cadence that's about 40 points per virtual server. If you want a finer or longer graph, the sampling interval and retention window are the two knobs, in the backend's `bandwidth-sampler.ts`.

## What "ping" actually measures

The ping value is **real network reachability of your server's host** — the backend opens a TCP connection to it and times how long that takes, showing `timeout` if it can't connect at all. This is deliberately *not* TeamSpeak's own `virtualserver_total_ping`, which is an average over the clients currently connected and reads as a meaningless `0` whenever nobody happens to be online.

By default it times a connection to the same host the manager already uses to reach the server. If that host is an internal or Docker-network address that doesn't represent what your users actually connect to, set a separate **ping target** on the server connection (Settings → your connection) — for example your server's public hostname — and the dashboard will measure reachability of *that* instead, without affecting any of the manager's own connections.

**Worth knowing:** because measurement runs continuously, the configured ping target is contacted every 30 seconds around the clock, even when no dashboard is open. That's a steady, tiny stream of connections you may notice in a firewall or connection log — it's the dashboard history being kept current, not something probing your server.

## Statistics vs. the Dashboard

There's a separate **Statistics** page, and it answers a different question. The Dashboard is about *one virtual server* — the one you've selected. Statistics is **instance-wide**: how many virtual servers are online out of the total, combined users and channels across all of them, the instance uptime, and current bandwidth for the whole instance. Use the Dashboard for day-to-day watching of a server, Statistics for the health of the whole TeamSpeak instance at once.

***
v0.2, last edited 26.09.2026
