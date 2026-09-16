# Deployment

> 🚧 This page is still being written. The reverse-proxy notes will move here from the README.

Planned content:

* Running behind a reverse proxy (nginx, Traefik, Caddy)
* **Coolify** — using `docker-compose.coolify.yml`, currently described in the [README](https://github.com/DomeNinchen/ts6forkmanager#coolify--reverse-proxy)
* Connecting to a TeamSpeak server that lives in another Docker network
* Updating, and what the Update Status page tells you
* Backups: what to keep

One thing that catches people out when putting this behind a proxy: **the sidecar's WebRTC media ports (`50000-50100/udp`) must stay published directly.** That is UDP traffic and cannot pass through an HTTP reverse proxy, so it needs its own firewall rule on the host. Video streaming will fail silently otherwise, while everything else works fine.

***
v0.2, last edited 17.09.2026
