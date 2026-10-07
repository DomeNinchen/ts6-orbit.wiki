# Setup: TeamSpeak elsewhere (or rented)

Your TeamSpeak server runs on a different machine than TS6 Manager — another VPS of yours, a box at home, or a server rented from a TeamSpeak host.

If both run on the same host, use [Setup: TeamSpeak on the same machine](Setup-Same-Machine) instead.

## What's different about this setup

Everything the manager does goes over the network to another machine. That changes three things, and they are the three things people get stuck on:

1. You may not be able to enable WebQuery yourself
2. The query port has to be reachable across the network — which means deciding who else can reach it
3. The TeamSpeak server's allowlist needs the manager's **own outbound address**, which is not obvious to look up

## 1. Enable WebQuery on the TeamSpeak server

WebQuery is the HTTP query interface, off by default on TeamSpeak 6, and separate from the old raw/telnet ServerQuery on port 10011.

**If you control the server**, set `query_protocols` to include `http` in `tsserver.yaml`, together with `query_http_ip` and `query_http_port` (default `10080`) — or pass the same as command-line flags. Restart afterwards.

**If you rent the server**, you probably cannot change this yourself. Some hosts expose it in their panel; otherwise ask support to enable the **HTTP query interface** and tell you the port.

> Be aware that some hosts refuse, or only offer the older raw ServerQuery. This manager does not support raw/telnet — WebQuery is required for everything except the music bots. Worth clarifying before you build anything on top.

**If your host gives you no WebQuery access at all**, you can still add the connection **without an API key** (see [step 5](#5-add-the-connection)). The music bots join the server like any other TeamSpeak client and need only the host and the voice port, so they work; every page that needs WebQuery is hidden while that connection is selected. [Music Bots](Music-Bots#on-a-connection-without-webquery) lists what differs.

## 2. Get the API key

WebQuery authenticates with an API key rather than a password.

A self-hosted server prints a `serveradmin` key once, on its very first startup, in a log block titled "Server Query Admin Account created". Otherwise generate one with the `apikeyadd` query command, or ask your host for one.

> **This key grants full server administration.** Treat it exactly like a root password — and see the firewall note below, because on a remote setup it travels over the network.

## 3. Make the query port reachable — and only to you

The manager connects out to `your-server:10080`. That port has to be open on the TeamSpeak side.

**Do not simply open it to the internet.** Anything that reaches it can attempt to authenticate, and the key behind it is a full administrative credential. Restrict it to the manager's address at the firewall:

```bash
# on the TeamSpeak server, allowing only the manager's IP
ufw allow from <manager-public-ip> to any port 10080 proto tcp
```

If your host manages the firewall, ask them to restrict it the same way.

**If the connection is plain HTTP**, the API key crosses the network unencrypted. If your server offers HTTPS for the query interface, prefer it. Should it use a self-signed certificate, set `TS_ALLOW_SELF_SIGNED=true` on the backend (see [Configuration](Configuration)) — but only when you know the certificate.

## 4. Add the manager to the query IP allowlist

TeamSpeak keeps an allowlist (`query_ip_allowlist.txt`) containing only the loopback address by default. **The address the manager connects from has to be in it**, or the connection is dropped after being accepted — a silent failure with nothing useful logged.

TeamSpeak's own documentation recommends exactly this for a web administration interface: add its IP to the allowlist.

Find the manager's outbound address by asking from the machine the manager runs on:

```bash
curl -s https://api.ipify.org
```

Then add it on the TeamSpeak server and restart:

```bash
echo <manager-public-ip> >> /var/tsserver/query_ip_allowlist.txt
```

> If the manager sits behind a dynamic IP, this breaks whenever the address changes. A fixed IP, or a small CIDR range you control, saves a lot of confusion later.

## 5. Add the connection

In the manager: **Settings → Connections → Add**.

| Field | Value |
|---|---|
| Host | The TeamSpeak server's public hostname or IP |
| WebQuery port | `10080`, or whatever your host told you |
| API key | From step 2. **Optional** — leave it empty if your host gives you no WebQuery access; only the music bots work then |

Unlike the same-machine setup, the host field is straightforward here — it is the same address you would use from anywhere else.

Press **Test Connection** before saving. It surfaces the real reason for a failure — a refused connection, a timeout, or TeamSpeak's own error message. A connection without an API key has nothing to test, so the button is greyed out for it.

Changes to a connection — host, ports, key, enabling or disabling it — take effect straight away; the manager does not need a restart. Deleting a connection also stops its music bots and bot flows.

## 6. Optional: SSH, for events and files

Only needed for bot flows that react to server events or chat commands — a client joining, leaving, or moving channel — for the live event feed in the [Query Console](Query-Console#live-events), and for the Files page and icon picker. Scheduled flows and webhooks work over WebQuery alone.

This needs a **second** port reachable (`10022` by default) and, on a rented server, usually a second request to your host. The same firewall reasoning applies: restrict it to the manager's address.

## 7. First things to set up

1. **Create your admin account** at `/setup`
2. **Consider a Bot Identity** (Settings → Connections → Bot Identity) so automated actions appear under their own name in TeamSpeak's logs
3. **Enable two-factor authentication** under Settings → Account — especially here, since a remote setup usually means the manager is reachable from the internet too

## If it doesn't connect

| Symptom | Likely cause |
|---|---|
| Timeout | Firewall on the TeamSpeak side, or the port isn't open at all |
| Connection refused | WebQuery isn't enabled, or it's a different port than you were told |
| Connects, then drops silently | The IP allowlist (step 4) — the most common one in this setup |
| Worked, then stopped | The manager's outbound IP changed and no longer matches the allowlist |
| TLS/certificate errors | A self-signed certificate on the query interface — see step 3 |

***
v0.7, last edited 07.10.2026
