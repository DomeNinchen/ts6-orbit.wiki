# Getting Started

The [README's Quick Start](https://github.com/DomeNinchen/ts6forkmanager#quick-start-docker) has the exact commands for getting the containers running. This page covers the part that actually trips people up: **connecting it to your TeamSpeak server.**

## Before you start

Your TeamSpeak server needs **WebQuery (the HTTP query interface) enabled**. This is not the old raw/telnet ServerQuery on port 10011 — it is a separate HTTP interface, and on TeamSpeak 6 it is **off by default**.

**Your TeamSpeak server does not have to be on the same machine as this manager.** It can be anywhere the manager can reach over the network. How you enable WebQuery depends on how that server runs:

* **Config file** — `query_protocols` must include `http`, alongside `query_http_ip` and `query_http_port` (default `10080`), in `tsserver.yaml`
* **Command line** — the same settings as flags
* **Docker** — the official image maps them to environment variables, e.g. `-e TSSERVER_QUERY_HTTP_ENABLED=1 -e TSSERVER_QUERY_HTTP_PORT=10080 -p 10080:10080/tcp`
* **Rented from a host** — you may not be able to change this yourself. Ask them to enable the HTTP query interface; some panels expose it as a toggle

A common and confusing failure when running in Docker: the port *appears* open and connections are accepted, then immediately reset. That means Docker's port forwarding is answering but nothing is listening behind it — WebQuery isn't actually enabled inside the container.

## The API key

WebQuery authenticates with an API key, not a password.

Your server prints a `serveradmin` API key **once, on its very first startup ever**, in a log block titled "Server Query Admin Account created". If you still have the logs, you can find it again:

```
docker logs <your-ts-container> 2>&1 | grep -i apikey
```

If that key is gone, you can create a new one with the `apikeyadd` query command, or through your server's admin tooling.

> **Keep this key.** It is equivalent to full server administration.

## Adding the connection

**Settings → Connections → Add**, then fill in:

| Field | What it is |
|---|---|
| Host | Where your TeamSpeak server is reachable *from the backend container* |
| WebQuery port | Usually `10080` |
| API key | The key from above |

"Host" is the field people most often get wrong, because it is resolved **from inside the backend container** — not from your laptop, and not from the host machine.

* **TeamSpeak on another machine or rented from a host** — use its public hostname or IP, exactly as you would from anywhere else
* **TeamSpeak in Docker on the same host** — `localhost` will *not* work, because the backend's own `localhost` is the backend container. Use the host's LAN address, or put both containers on a shared Docker network and use the container name. [Deployment](Deployment) shows how to attach an external network
* **TeamSpeak installed natively on the same host** — use the host's LAN address rather than `localhost`, for the same reason

Use **Test Connection** before saving. It reports the real reason for a failure — a refused connection, or TeamSpeak's own error message — rather than just "failed".

### The server's own IP allowlist

TeamSpeak keeps a query IP allowlist (`query_ip_allowlist.txt`), which by default contains only the loopback address. **Whatever address this manager connects from has to be in it**, or the connection is dropped — and TeamSpeak's own documentation explicitly recommends adding a web administration interface's IP for exactly this reason.

Which address that is depends on your setup:

* **Manager on a different machine** — its public outbound IP
* **Manager in Docker beside TeamSpeak** — the connection arrives from the Docker bridge gateway, typically `172.17.0.1`, not from loopback

Add the appropriate entry and restart the TeamSpeak server, for example:

```
echo 172.17.0.0/16 >> /var/tsserver/query_ip_allowlist.txt
```

> If your TeamSpeak server is remote, think about who else can reach that query port. It authenticates with an API key that grants full server administration, so restrict access to it at the firewall rather than leaving it open to the internet.

## Do I also need SSH?

**Only for event-triggered bot flows** — the ones that react to something happening on the server, like a client joining, leaving, or moving between channels.

Everything else — the permission editor, group management, clients, channels, bans, music bots, scheduled and webhook-triggered flows — works over WebQuery alone.

The reason is that WebQuery is request/response only: it can ask questions and issue commands, but the server cannot push events back over it. Event subscriptions need a persistent connection, which is what SSH ServerQuery provides.

If you want those triggers, enable SSH ServerQuery on your TeamSpeak server (`TSSERVER_QUERY_SSH_ENABLED=1`, default port `10022`) and fill in the SSH fields on the same connection.

> The SSH username and password fields are intentionally shown empty after saving, and display `(unchanged)` when credentials are already stored — the browser is never sent the real values back. Leaving them blank on a later edit keeps what is already stored.

## First things to set up

1. **Create the admin account** at `/setup`. There are no default credentials by design.
2. **Add your server connection** as above.
3. **Consider a Bot Identity** (Settings → Connections → Bot Identity) if you plan to use bot flows. Without one, automated actions appear in TeamSpeak's logs under the same identity as your own manual actions. With one, they show up under a name you choose. It is entirely optional and changes nothing until you create it.
4. **Turn on two-factor authentication** for your own account under Settings → Account, if the instance is reachable from the internet.

***
v0.2, last edited 17.09.2026
