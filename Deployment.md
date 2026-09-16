# Deployment

The [README's Quick Start](https://github.com/DomeNinchen/ts6forkmanager#quick-start-docker) covers a plain Docker setup. This page covers running it behind a reverse proxy and the things that catch people out there.

## The one thing that always bites

**The sidecar's WebRTC media ports (`50000-50100/udp`) must stay published directly, whatever else you do.**

That is UDP traffic and cannot pass through an HTTP reverse proxy. It needs its own firewall rule on the host. If you forget, everything else works perfectly and only video streaming fails — usually with no obvious error, which makes it an unpleasant one to debug.

The port range is configurable via `ICE_UDP_PORT_MIN` / `ICE_UDP_PORT_MAX` (see [Configuration](Configuration)), but the published Docker ports and those variables must always agree.

## Coolify

Use [`docker-compose.coolify.yml`](https://github.com/DomeNinchen/ts6forkmanager/blob/main/docker-compose.coolify.yml) as a starting point. The differences from the standard compose file:

* No `ports` section on backend and frontend — the reverse proxy handles routing
* The sidecar's UDP media ports stay published directly, as above
* Set the domain on the **frontend** service (port 80)

## Reaching a TeamSpeak server in another Docker network

If your TeamSpeak server runs in its own Docker network, attach the backend to it as an external network:

```yaml
services:
  backend:
    networks:
      - ts6-network
      - ts-server-net

networks:
  ts-server-net:
    external: true
    name: your-ts-server-network-id
```

Then use the TeamSpeak container's name as the host when adding the connection. Remember that the host field is resolved **from inside the backend container** — see [Getting Started](Getting-Started).

## Behind nginx, Traefik or Caddy

The frontend is a plain static site served by nginx on port 80; the backend is an HTTP API on port 3001. Proxy the frontend as your public entry point and set `FRONTEND_URL` on the backend to your public origin, so CORS and any OAuth redirect URIs match.

Getting `FRONTEND_URL` wrong is a common cause of Single Sign-On failing with a redirect-URI mismatch, while everything else appears to work.

## Updating

**Settings → Update Status** shows the current and latest version for backend, sidecar and frontend, when it last checked, and a button to check again. It also rechecks on every login, so what you see straight after signing in is fresh rather than whatever the six-hourly background check last cached.

Updating itself is a rebuild and restart of the stack — the app never updates itself, deliberately: doing so would require giving the backend access to the Docker socket, which is effectively root on the host.

## What to back up

The database and the media library:

* the backend's `data/` directory (or its volume) — every setting, user, connection, bot flow and music bot
* whatever `MUSIC_DIR` points at, if you care about uploaded audio and video

Credentials inside the database are encrypted with `ENCRYPTION_KEY`, so a backup is only restorable together with that key. Keep it somewhere separate from the backup.

***
v0.3, last edited 17.09.2026
