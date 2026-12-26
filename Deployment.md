# Deployment

The [README's Quick Start](https://github.com/DomeNinchen/ts6-orbit#quick-start-docker) covers a plain Docker setup. This page covers running it behind a reverse proxy and the things that catch people out there.

## The one thing that always bites

**The sidecar's WebRTC media ports (`50000-50100/udp`) must stay published directly, whatever else you do.**

That is UDP traffic and cannot pass through an HTTP reverse proxy. It needs its own firewall rule on the host. If you forget, everything else works perfectly and only video streaming fails — usually with no obvious error, which makes it an unpleasant one to debug.

The port range is configurable via `ICE_UDP_PORT_MIN` / `ICE_UDP_PORT_MAX` (see [Configuration](Configuration)), but the published Docker ports and those variables must always agree. Nothing else of the sidecar is published: its HTTP API (port `9800`) is an internal interface of the stack, so the compose file leaves it inside the Docker network - do not add a `9800` mapping to your own copy. After an update, `docker port ts6-sidecar` should list only `udp` lines.

On a home server or behind NAT, open ports are not enough: the sidecar also has to announce an address the viewers can reach. Set `ICE_ANNOUNCE_IPS` to the host's LAN IP ([Configuration](Configuration#sidecar-video-streaming)); otherwise the stream shows as live but stays black. With a LAN address of its own for the sidecar, none of this applies the same way: see [Own LAN IPs per container](#own-lan-ips-per-container).

## Coolify

Use [`docker-compose.coolify.yml`](https://github.com/DomeNinchen/ts6-orbit/blob/main/docker-compose.coolify.yml) as a starting point. The differences from the standard compose file:

* No `ports` section on backend and frontend — the reverse proxy handles routing
* The sidecar's UDP media ports stay published directly, as above
* Set the domain on the **frontend** service, port **8080**. It was 80 before the containers ran [unprivileged](#running-unprivileged): a Coolify setup from before keeps pointing at 80 and answers 502 until that port is changed
* The file has the same one-shot `volume-init` service as the standard compose file; it is expected to end up `exited`. It was tried under plain Docker Compose, not inside Coolify itself. If Coolify reports the deployment as unhealthy because of it, exclude that service from the health check (Coolify's documentation describes `exclude_from_hc` for a one-time service like this)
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

Put this into a `docker-compose.override.yml`, not into `docker-compose.yml` ([below](#own-lan-ips-per-container)). Without the `!override` tag the list is added to the one in the compose file, which is what you want here: the backend keeps `ts6-network` and gains the second network.

## Own LAN IPs per container

On a NAS or home server (Unraid, for example) you may want each container to appear in your LAN as a device of its own: its own IP address, a fixed MAC for a DHCP reservation, a name in your router, firewall rules per device. Docker does that with a **macvlan** (or **ipvlan**) network attached to the host's network card.

**Keep it out of `docker-compose.yml`.** Changing that file, or forking the repository for it, means a conflict with every update that touches the same lines. Compose reads a `docker-compose.override.yml` next to it automatically, and git ignores that file. The repository ships [`docker-compose.override.example.yml`](https://github.com/DomeNinchen/ts6-orbit/blob/main/docker-compose.override.example.yml) for exactly this setup: copy it to `docker-compose.override.yml`, replace every value marked `CHANGE ME`, and check the result with `docker compose config` before `docker compose up -d`.

* **`!override` is the important part.** Without it Compose merges the network list of the override with the one in the compose file, and the containers end up on `ts6-network` *and* the LAN network. With it the list is replaced. It needs **Docker Compose 2.24.4 or later** (`docker compose version`; [Docker's documentation](https://docs.docker.com/reference/compose-file/merge/#replace-value)).
* **`ts6-network` no longer has to exist** once no service uses it. `volume-init` has no network at all and needs no change.
* **`dns` and `mac_address` are optional.** Container names keep working with a `dns` entry of your own: Docker keeps its internal resolver and only passes other names on to the server you set.

**The network itself.** Unraid brings one along (`br0`), so the example's name fits as it is. Elsewhere you create it once on the host, with the subnet and gateway of your LAN and the host's network card as the parent - roughly `docker network create -d macvlan --subnet <LAN subnet> --gateway <router> -o parent=<card> br0`. Pick container addresses your router's DHCP does not hand out.

**What changes with own IPs:**

* **Port mappings no longer apply.** The web interface is at `http://<frontend IP>:8080`, not on port 3000 of the host, and the sidecar's media ports (`50000-50100/udp`) sit directly on the sidecar's address: a port forwarding in your router points at the sidecar, not at the host.
* **Video streaming.** The sidecar offers its own address to viewers, and on the LAN network that address is reachable from the LAN, so viewers there need no [`ICE_ANNOUNCE_IPS`](#the-one-thing-that-always-bites). If you set it anyway, use the sidecar's IP, not the host's.
* **The backend and the sidecar become reachable from your whole LAN.** In the standard setup the backend port (3001) is open on the host only and the sidecar's HTTP API (9800) not at all; the sidecar API has no sign-in, and a backend reached directly believes whatever `X-Forwarded-For` a visitor sends. Limit both to the frontend and the backend on your firewall or router. Alternatively give only the frontend a LAN address and leave it on `ts6-network` as well (list both under `networks: !override`), so the backend and the sidecar stay internal.
* **`TRUST_PROXY` stays at `1`** as long as visitors reach the frontend container directly: its nginx is still the only proxy. A reverse proxy of your own in front of it counts as one more, as [below](#the-visitors-address-behind-a-reverse-proxy).
* **The host cannot reach its own macvlan containers.** Linux keeps a macvlan parent interface and its containers apart, so the Docker host (and a reverse proxy running on it) gets no answer from the containers' addresses, while every other device in the LAN does. ipvlan in L2 mode has the same restriction. Docker's documentation names two ways around it: a macvlan interface on the host itself with an address of its own in the same subnet (often called a shim), or attaching the container to a bridge network as well.

## Behind nginx, Traefik or Caddy

The frontend is a plain static site served by nginx on port 8080 inside its container (the compose file publishes it as 3000); the backend is an HTTP API on port 3001. Proxy the frontend as your public entry point and set `FRONTEND_URL` on the backend to your public origin, so CORS and any OAuth redirect URIs match.

Getting `FRONTEND_URL` wrong is a common cause of Single Sign-On failing with a redirect-URI mismatch, while everything else appears to work.

The [self-service portal](Self-Service-Portal) for TeamSpeak users lives under the same address and needs no rule of its own. To make the portal public while the admin interface stays private, see [A public self-service portal](#a-public-self-service-portal).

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

## Webhooks behind a reverse proxy

[Bot flow webhooks](Bot-Flows#calling-a-webhook) are the one part of the manager that outside systems call without signing in, so two things about the proxies in front matter:

* **Callers send the secret in the `X-Webhook-Secret` header.** Proxies write the full address of every request into their access logs, query string included, but usually not the request headers. A secret in the address (`?secret=...`) therefore ends up in every proxy log on the way and in anything that collects those logs. The Bot Flows page shows which flows still get calls of that form.
* **The smallest body limit on the way wins.** The manager accepts webhook bodies up to its own limit (1 MB by default, adjustable on the Bot Flows page). The frontend container's nginx lets far more through, but a proxy of your own may stop earlier: nginx, for example, refuses anything above its default of 1 MB with its own 413 page before the manager sees it. If a caller needs more, raise the limit in both places (in nginx that is `client_max_body_size`, which can be set for the webhook path alone).
* **Rate limits count per visitor address**, so `TRUST_PROXY` has to be right ([above](#the-visitors-address-behind-a-reverse-proxy)); otherwise every caller shares the proxy's address and its limit.

## A public self-service portal

The [self-service portal](Self-Service-Portal) is meant for your TeamSpeak users, so it usually has to be reachable from the internet. The admin interface does not, and many admins prefer to keep it to their own network or a VPN. Both live under the same address, so the split happens at your reverse proxy: let only what the portal needs through from outside, and answer everything else with an error.

What the portal page needs, measured on a production build:

* the page itself: `/portal` and everything below `/portal/`
* the built files: everything below `/assets/`
* two small files in the site root: `/theme-init.js` (sets the colour scheme before the page draws; without it the portal opens in the wrong scheme) and the favicons `/favicon-*.png`
* the portal's own API: everything below `/api/portal/`

It does not need the rest of the API, the live-events connection (`/ws`) or the start page. A rough nginx sketch for the server block your users reach (adapt the upstream to where the manager's frontend listens, `127.0.0.1:3000` with the shipped compose file):

```nginx
location = /portal              { proxy_pass http://127.0.0.1:3000; }
location /portal/               { proxy_pass http://127.0.0.1:3000; }
location /assets/               { proxy_pass http://127.0.0.1:3000; }
location = /theme-init.js       { proxy_pass http://127.0.0.1:3000; }
location ~ ^/favicon-[0-9]+\.png$ { proxy_pass http://127.0.0.1:3000; }
location /api/portal/           { proxy_pass http://127.0.0.1:3000; }
location /                      { return 404; }
```

Keep your usual `proxy_set_header` lines (`Host`, `X-Forwarded-For`, `X-Forwarded-Proto`) in that block, and reach the admin interface another way (a second server block limited to your addresses, a VPN, an SSH tunnel). Other proxies have the same kind of path rules.

Things to keep in mind:

* **`TRUST_PROXY` has to be right** ([above](#the-visitors-address-behind-a-reverse-proxy)). The portal limits sign-in attempts and token renewals per visitor address; with the wrong number all your users share one address and lock each other out after a handful of sign-ins.
* **Check it from outside** after a reload: `/portal` and `/api/portal/servers` should answer, `/`, `/login` and `/api/health` should not. For example with `curl -s -o /dev/null -w '%{http_code}\n' https://your.domain/api/health`, which should print 404 (or whatever error your rule returns).
* **The portal only lists what you switched on.** `/api/portal/servers` names the virtual servers whose portal is on and the links you entered for them, nothing else.

## Running unprivileged

None of the three containers runs as root. The backend and the sidecar run as uid/gid `1000` (they share the music volume, so they have to agree), the frontend's nginx as uid `101`.

* **The data volumes.** `backend-data` and `music-data` have to belong to uid `1000`. A new installation gets that by itself. An installation from before the change has root-owned volumes, so the compose files have a one-shot service, `volume-init`: it runs as root on every `docker compose up`, hands both volumes to `1000:1000`, and exits before the sidecar and the backend start. `Exited (0)` next to it in `docker compose ps -a` is how it should look (`docker compose ps` does not list it). The update itself is the usual one, nothing extra. The service changes the owner of everything inside both volumes: if you have pointed `music-data` at a folder that another application writes to as well, take the service out of your compose file (or adapt its command) and manage that folder's ownership yourself.
* **Bind mounts and compose files of your own.** The service only knows the two named volumes. If you replaced them with directories on the host, or run the images without these compose files, give the directories to uid `1000` once (`chown -R 1000:1000 <directory>`). Forget it and the backend stops right at the start with `unable to open database file`.
* **Files that come from outside.** Whatever the containers have to *write* must be writable for uid `1000`. That includes a `cookies.txt` mounted through `YT_COOKIE_FILE`: yt-dlp rewrites it after a run and ends with a `PermissionError` if it cannot, so make it writable for uid `1000` or upload the cookies under **Settings → YouTube** instead (they then live in the data volume). A media folder you share with another application only has to be readable for the sidecar; the backend needs to write into it to add or delete files.
* **The frontend listens on 8080 inside its container.** An unprivileged nginx may not bind a port below 1024 on every container runtime. The compose file publishes it as `3000:8080`, so whoever uses port 3000 notices nothing: a host nginx in front of it keeps pointing at `127.0.0.1:3000`. Whoever reaches the container directly (Coolify's domain setting, a proxy on the Docker network) has to use `8080` now.
* **If you had changed the port mapping in your `docker-compose.yml`** (to `127.0.0.1:3000:80`, say, or another host port), the update changes the same line. `git pull --autostash` then reports a conflict in that file, but ends without an error and leaves conflict markers (`<<<<<<<`) in it; the `docker compose up` after it refuses the file with a YAML error and changes nothing, so the old stack keeps running. Resolve the conflict in the file (keep your host side, write `8080` as the container side), mark it resolved with `git add`, drop the leftover entry of `git stash list`, and run the update command again. The same applies to any other line of that file that you changed and the update changed too. Moving such changes into a `docker-compose.override.yml` ([Updating](#updating)) avoids this for good.

## Updating

**Settings → Update Status** shows the current and latest version for backend, sidecar and frontend, when it last checked, and a button to check again. It also rechecks on every login, so what you see straight after signing in is fresh rather than whatever the six-hourly background check last cached.

Updating itself is a rebuild and restart of the stack — the app never updates itself, deliberately: doing so would require giving the backend access to the Docker socket, which is effectively root on the host.

**Monthly releases.** Every finished month is published as a [release](https://github.com/DomeNinchen/ts6-orbit/releases) on the 1st of the next: that month's changelog section as notes, the backend, frontend and sidecar versions it ended on in the title, and a tag `vYYYY.MM` on the state of `main` at the end of the month. *Watch → Custom → Releases* on the repository notifies you of each one. An update still takes the newest state of `main`, not the latest release, so `git pull` brings in changes from the running month as well.

**Local changes belong in `docker-compose.override.yml`**, not in `docker-compose.yml` and not in a fork of the repository. An update pulls a new `docker-compose.yml`; a changed copy of it runs into conflicts, and a fork does not get updates until you sync it yourself. The override file is read automatically on every `docker compose` command and ignored by git, so it survives every update: other ports, extra environment variables, another network, [own LAN IPs](#own-lan-ips-per-container). Use `!override` where a list such as `ports:` or `networks:` has to be replaced rather than extended, and check the merged result with `docker compose config`. If you changed `docker-compose.yml` before, move those changes into the override and restore the original file with `git checkout docker-compose.yml`.

### What the backend does when it starts

Every start of the backend container runs the same steps before the server answers:

1. It looks for a newer yt-dlp. If that fails (no network, say), it carries on with the one it has.
2. It brings the database up to date through versioned migrations: a brand-new database is built from scratch, and an existing one has any migrations it is still missing applied. The first start after moving to this scheme adopts an existing database into the migration history once, without changing its data. **Before a start that would actually change the database** (apply a migration), it first copies the database into a `backups/` folder next to it in `data/` (the `backend-data` volume), and only then applies the change; a start with nothing to apply takes no copy. If an existing database does not match what the migrations expect, the start stops and changes nothing ([Troubleshooting](Troubleshooting#the-database-does-not-match-or-a-migration-fails)).
3. It adds default settings that are missing, and starts.

About the copies:

* Each is named after the time it was taken and the backend version that was about to start (`…-before-2.71.0.db`), so the newest copy before an update holds the data of the version you came from.
* `DB_BACKUP_KEEP` (default `5`, [Configuration](Configuration#backend)) sets how many are kept; the oldest go first. A copy is about as large as the database, so plan room for that many on the volume.
* One copy per version: if the new version fails to start and the container restarts again and again, the copy from before the update stays and is not replaced.
* If the copy cannot be written (the volume is full, say), the container stops before it touches the database, and its log says why ([Troubleshooting](Troubleshooting#restoring-the-database-from-a-backup)).
* Only the backend user can read them: they hold password hashes, sign-in tokens and the encrypted TeamSpeak credentials. Treat them like the database itself. The credentials in a copy can only be decrypted with the `ENCRYPTION_KEY` (or `JWT_SECRET`) of the installation that wrote it.

These database steps add a second or two to every start.

### The short gap while the containers are replaced

During the build the old containers keep serving as usual. Only when `docker compose up` replaces them is nobody answering for a few seconds (more if the backend takes long to start). The same happens with the scheduled restart.

* **Pages that are already open** show a notice that the manager is not reachable and carry on by themselves once it answers again: they reload if the update brought a new frontend, otherwise they only fetch fresh data, so nothing typed into a form is lost. Nothing to configure. A visible page looks for this every 15 seconds, and at once when you come back to its tab (from backend 4.19.2 and frontend 4.27.4). If the restart was over before it looked, there is no notice: the page fetches fresh data, and for a new frontend a bar offers **Reload page**.
* **A page opened in exactly that moment** (a restored tab after starting the browser, say) reaches nobody. With a reverse proxy of your own in front of the manager, the visitor gets that proxy's bare `502 Bad Gateway` and has to reload by hand. The proxy can answer with a small page instead that reloads itself. In nginx, roughly the following; it is a sketch - which file it goes into depends on your distribution and setup, and the wording is yours to change:

```nginx
# inside the server block that serves the manager
error_page 502 504 =503 @manager_restarting;
location @manager_restarting {
    default_type text/html;
    add_header Retry-After 5 always;
    add_header Cache-Control no-store always;
    return 503 '<!doctype html><meta charset="utf-8"><meta http-equiv="refresh" content="5"><title>Restarting</title><p>The manager is restarting. This page reloads by itself in a few seconds.</p>';
}
```

`error_page` only catches the errors nginx produces itself (nobody behind the upstream address), not a 502 the manager's own container sends, so the app still sees those. Reload nginx the way your system does after checking the configuration (`nginx -t`). To try it, stop the frontend container for a moment (`docker stop ts6-frontend`): the manager's address now answers `503` with that page instead of `502`; `docker start ts6-frontend` brings it back.

### When only the backend is replaced

An update often replaces only the backend container, and Docker may give the new one a different IP address in the network. The frontend container's nginx reaches the backend by its service name `backend` and looks that name up again while it runs (frontend 3.159.5 and later; an answer is kept for 10 seconds), so it follows the new address by itself. The frontend container does not have to be restarted along with it.

* **The lookup goes through the DNS server of the frontend container's network**, as listed in its `/etc/resolv.conf`. In a Compose network that is Docker's own DNS (`127.0.0.11`), also with a `dns:` entry of your own ([Own LAN IPs per container](#own-lan-ips-per-container)). The frontend's log names it at every start: `backend is looked up through …`.
* **Backend and frontend must share a network** in which the backend answers to the name `backend`. All compose files in the repository do that. If you rename the service in a compose file of your own, the frontend no longer finds it.
* **Another container runtime with its DNS server elsewhere:** set `NGINX_RESOLVER` on the frontend container ([Configuration](Configuration#frontend)).
* Before frontend 3.159.5, nginx looked the backend up only once, at its own start. A backend that came back with a new IP then got `502` for every request until the frontend container was restarted too ([Troubleshooting](Troubleshooting#the-web-interface-answers-502-bad-gateway)).

## The images, and how they stay patched

The backend and the sidecar are built on Debian 13 and the frontend on Alpine with nginx; the Dockerfiles in the repository are the whole recipe.

* **Health.** Each image reports whether it answers (the backend on `/api/health`, the sidecar on `/health`, the frontend through nginx). The status column of `docker ps` or `docker compose ps` says `healthy` once it does; the backend takes up to a minute after a start, because it updates yt-dlp and runs the database migrations first. Docker does not restart a container for being unhealthy - it is information, for you and for monitoring.
* **Operating-system patches arrive with a rebuild.** A running container never patches itself; a build installs the updates that are published at that moment (on top of whatever the base image already had). The backend and sidecar images check Debian's package lists on every build, so even the usual cached update reinstalls their system packages as soon as Debian has published new ones, and stays quick when Debian has not. An update of the app is a rebuild, so it patches the images too; if you leave the app alone for a long time, rebuild now and then anyway, with a fresh pull of the base images (Docker only fetches a newer base image, for example a newer Node.js or Go, when you ask it to pull).
* **Nothing is installed that nothing runs.** The backend image has no `curl`, `npm` or `pnpm` (and no TypeScript compiler); to try a URL from inside the Docker network, use `node` - it has `fetch` built in.
* **Scanning the images yourself.** The repository runs a [Trivy](https://trivy.dev/) scan of all three images and of the source every Monday and on demand; the results are in the repository's Security tab on GitHub. Expect one kind of finding to remain in any scanner: Debian packages for which Debian has not published a fix yet (they disappear with a rebuild once Debian ships one). The containers [run unprivileged](#running-unprivileged), so the scanner's "image user should not be root" note is gone. A finding with a fixed version listed is the signal to rebuild.

## What to back up

The database and the media library:

* the backend's `data/` directory (or its volume) — every setting, user, connection, bot flow and music bot
* whatever `MUSIC_DIR` points at, if you care about uploaded audio and video

The [Backups](Backups) page backs up the database on demand or on a schedule, downloads a backup as a ZIP, takes one back by upload, and restores one. Uploading goes through any reverse proxy of your own, whose request size limit has to allow the size of your backups. Those backups, and the automatic copies in `data/backups/` ([above](#what-the-backend-does-when-it-starts)), sit on the same volume as the database: they help after a mistake or an update that went wrong, not when the disk or the volume is lost. Download the ones that matter, let the page copy every backup to a directory outside the volume that you mount into the backend container ([Backups](Backups#copies-outside-the-volume)), or back up `data/` with your server's own backups, which includes them. A passphrase set on the page encrypts those copies and the downloads; keep it, like the key, apart from the backups.

Credentials inside the database are encrypted with `ENCRYPTION_KEY`, so a backup is only restorable together with that key. Keep it somewhere separate from the backup. Restored files have to belong to uid `1000` again ([above](#running-unprivileged)); for the named volumes of the compose file the next `docker compose up` takes care of that.

***
v0.28, last edited 26.12.2026
