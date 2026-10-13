# Deployment

The [README's Quick Start](https://github.com/DomeNinchen/ts6forkmanager#quick-start-docker) covers a plain Docker setup. This page covers running it behind a reverse proxy and the things that catch people out there.

## The one thing that always bites

**The sidecar's WebRTC media ports (`50000-50100/udp`) must stay published directly, whatever else you do.**

That is UDP traffic and cannot pass through an HTTP reverse proxy. It needs its own firewall rule on the host. If you forget, everything else works perfectly and only video streaming fails — usually with no obvious error, which makes it an unpleasant one to debug.

The port range is configurable via `ICE_UDP_PORT_MIN` / `ICE_UDP_PORT_MAX` (see [Configuration](Configuration)), but the published Docker ports and those variables must always agree. Nothing else of the sidecar is published: its HTTP API (port `9800`) has no sign-in, so the compose file leaves it inside the Docker network, where only the backend reaches it - do not add a `9800` mapping to your own copy. After an update, `docker port ts6-sidecar` should list only `udp` lines.

## Coolify

Use [`docker-compose.coolify.yml`](https://github.com/DomeNinchen/ts6forkmanager/blob/main/docker-compose.coolify.yml) as a starting point. The differences from the standard compose file:

* No `ports` section on backend and frontend — the reverse proxy handles routing
* The sidecar's UDP media ports stay published directly, as above
* Set the domain on the **frontend** service (port 80)
* Coolify's own proxy in front of the frontend container counts for [`TRUST_PROXY`](#the-visitors-address-behind-a-reverse-proxy) like any other; **Settings → Network** shows the number that fits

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

## The visitor's address behind a reverse proxy

The backend learns who is connecting from the `X-Forwarded-For` header, and it only believes that header as far as it is told how many proxies stand between it and the internet. That number is `TRUST_PROXY` (see [Configuration](Configuration)); the address it produces is what the sign-in rate limit counts per visitor, what the [Connection Journal](Connection-Journal) records, and whom an [IP ban](Connection-Journal#banning-an-address) turns away - with the wrong number a ban hits your proxy (which is why private addresses cannot be banned) or misses the visitor.

* **The default is `1`:** the frontend container's own nginx, and nothing in front of it. That fits a plain Docker setup where you open port 3000 directly.
* **A proxy of your own in front of that container counts as one more** (a host nginx, Traefik, Caddy, Coolify's proxy). Set `TRUST_PROXY=2` for one of them, and so on. Measured with two nginx in a row and the default: the backend took the proxy for the visitor, so a second visitor was refused ("Too many attempts") after the first one's failed logins; with `2` each visitor had their own limit.
* **Too high is worse than too low.** One proxy more than there really is, and an address the visitor wrote into the header himself is believed. Instead of a number, `TRUST_PROXY` also takes a comma-separated list of the proxies' addresses or networks (for example your Docker network), which cannot be fooled this way.
* **Your proxy has to send the header.** In nginx that is `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` (adapt it to whatever proxy you run).
* **Check it instead of counting:** **Settings → Network** shows how your own request arrived (every address in the chain, nearest to the backend first), which one the backend takes for you, and the number that would make the first public address the visitor. Compare it with an address you know is yours; if it is not, a CDN or another proxy sits in between.
* **The backend port (3001) is published on `127.0.0.1` only** in the compose file. The frontend container reaches the backend over the Docker network, so it does not need the host's network. If you open that port to the outside anyway, anybody can write their own `X-Forwarded-For` and be believed, whatever `TRUST_PROXY` says.

## File uploads and downloads behind a reverse proxy

The **Files** page uploads a file as a single request whose body is the raw file, up to `FILES_MAX_UPLOAD_MB` (100 MB by default; see [Configuration](Configuration)). The frontend container's nginx already has a location for it - no size cap, no buffering to disk first. A reverse proxy of your own in front of it needs the same treatment, or a larger upload fails with HTTP 413 ([how to recognise and fix that](Troubleshooting#http-413-upload-rejected-by-a-reverse-proxy)) or runs into a timeout. An update of the stack refreshes the container's nginx but never a proxy of yours, so this is a one-time step on your side:

* **Request size.** nginx's default `client_max_body_size` is **1 MB**. Raise it to at least your `FILES_MAX_UPLOAD_MB`, or set it to `0` for the upload path and let the app enforce the limit.
* **Buffering.** nginx collects a whole request body before passing it on unless `proxy_request_buffering off;` is set. The app copes (it asks the TeamSpeak server for a fresh transfer ticket when the body finally arrives), but it doubles the disk use and delays the start of the transfer, so turn it off for the upload path - `~ ^/api/servers/[0-9]+/vs/[0-9]+/files/[0-9]+/uploads/`.
* **Timeouts.** A big file on a slow line takes minutes; a `proxy_read_timeout` and `proxy_send_timeout` of an hour for that path leave room.

In nginx that adds up to roughly the following. It is a sketch: which file it goes into depends on your distribution and on how you installed nginx, and the `proxy_pass` target is wherever your existing location sends the manager's traffic.

```nginx
# inside the server block that serves the manager
location ~ ^/api/servers/[0-9]+/vs/[0-9]+/files/[0-9]+/uploads/[A-Za-z0-9_-]+$ {
    client_max_body_size 0;            # the app enforces FILES_MAX_UPLOAD_MB itself
    proxy_request_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    proxy_pass http://127.0.0.1:3000;  # same upstream as your other location for the manager
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

A download is a one-time link the browser opens (`/api/file-downloads/...`). `proxy_buffering off;` for that path lets nginx stream it instead of collecting the whole file first.

Separately from the proxy, the backend has to reach the TeamSpeak server's own **file-transfer port** (`30033` by default). The query connection can work while that port is closed to the backend - the Files page then lists files fine and fails when an upload or download actually starts, saying it could not reach the file-transfer port.

## Live events behind a reverse proxy

The [Query Console's live events](Query-Console#live-events) arrive as one long-lived response (`GET /api/servers/<id>/console/events`, a server-sent-events stream). A proxy in front of the app has to pass it on as it arrives and must not close it for being idle.

* **The frontend container's own nginx does both**, with nothing to configure. The backend marks the stream `X-Accel-Buffering: no`, which tells nginx not to collect it, and sends a ping every 15 seconds, well inside nginx's 60-second read timeout. (Tested through that container's `/api` location: an event came through in about a tenth of a second, and the stream stayed open and still delivered after 75 seconds without any event.)
* **A proxy of your own in front of that** has to do the same. Traefik, Caddy and CDNs have not been tested here; if events arrive in bursts or not at all while everything else works, check response buffering and idle timeouts for that path first.
* The page treats a stream that has been silent for 45 seconds as dead and opens a new one, so a proxy that drops idle connections only costs a short gap.

## Updating

**Settings → Update Status** shows the current and latest version for backend, sidecar and frontend, when it last checked, and a button to check again. It also rechecks on every login, so what you see straight after signing in is fresh rather than whatever the six-hourly background check last cached.

Updating itself is a rebuild and restart of the stack — the app never updates itself, deliberately: doing so would require giving the backend access to the Docker socket, which is effectively root on the host.

## The images, and how they stay patched

The backend and the sidecar are built on Debian 13 and the frontend on Alpine with nginx; the Dockerfiles in the repository are the whole recipe.

* **Health.** Each image reports whether it answers (the backend on `/api/health`, the sidecar on `/health`, the frontend through nginx). The status column of `docker ps` or `docker compose ps` says `healthy` once it does; the backend takes up to a minute after a start, because it updates yt-dlp and syncs the database first. Docker does not restart a container for being unhealthy - it is information, for you and for monitoring.
* **Operating-system patches arrive with a rebuild.** Every build installs the updates that are published at that moment (on top of whatever the base image already had), and a running container never patches itself. An update of the app is a rebuild, so it patches the images too; if you leave the app alone for a long time, rebuild now and then anyway, with a fresh pull of the base images.
* **Nothing is installed that nothing runs.** The backend image has no `curl`, `npm` or `pnpm` (and no TypeScript compiler); to try a URL from inside the Docker network, use `node` - it has `fetch` built in.
* **Scanning the images yourself.** The repository runs a [Trivy](https://trivy.dev/) scan of all three images and of the source every Monday and on demand; the results are in the repository's Security tab on GitHub. Expect two kinds of findings to remain in any scanner: Debian packages for which Debian has not published a fix yet (mostly ffmpeg's libraries; they disappear with a rebuild once Debian ships one), and the note that the containers run as root, which is a known open item. A finding with a fixed version listed is the signal to rebuild.

## What to back up

The database and the media library:

* the backend's `data/` directory (or its volume) — every setting, user, connection, bot flow and music bot
* whatever `MUSIC_DIR` points at, if you care about uploaded audio and video

Credentials inside the database are encrypted with `ENCRYPTION_KEY`, so a backup is only restorable together with that key. Keep it somewhere separate from the backup.

***
v0.10, last edited 13.10.2026
