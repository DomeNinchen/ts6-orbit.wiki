# Getting Started

Getting the containers running takes about two minutes — the [README's Quick Start](https://github.com/DomeNinchen/ts6forkmanager#quick-start-docker) has the exact commands.

Connecting it to your TeamSpeak server is the part that actually trips people up, and how you do it depends on where that server lives. **Pick your situation:**

| | |
|---|---|
| **[TeamSpeak on the same machine](Setup-Same-Machine)** | Both run on one host — a home server or a single VPS |
| **[TeamSpeak elsewhere, or rented](Setup-Remote-or-Hosted)** | Another machine of yours, or a server from a TeamSpeak host |

Both walk you through the whole thing. The rest of this page explains the two concepts worth understanding first, so those steps make sense rather than being copied blindly.

## What WebQuery is, and why it has to be on

TeamSpeak servers are administered through a **query interface** — a text protocol that does everything the GUI client can't, including everything this manager does.

TeamSpeak 6 offers it in two forms:

* **WebQuery** — over HTTP, authenticated with an API key. **This is what the manager needs**, and it is off by default
* **SSH ServerQuery** — over SSH, authenticated with a username and password. Optional here, see below

The old raw/telnet ServerQuery on port 10011 is neither used nor supported.

Because WebQuery is off out of the box, enabling it is the first real step of either setup guide — and on a rented server it may be something only your host can do.

## Why SSH is optional, and what you lose without it

**SSH is needed for exactly one thing: bot flows triggered by server events** — a client joining, leaving, or moving between channels.

Everything else runs over WebQuery alone: the permission editor, groups, clients, channels, bans, music bots, video streaming, and bot flows triggered by schedules, webhooks or chat commands.

The reason is structural rather than arbitrary. WebQuery is request/response: the manager can ask questions and issue commands, but the server has no way to push an event back over it. Subscribing to events needs a connection that stays open, which is what SSH ServerQuery provides.

So if you never want event-driven automation, you can skip SSH entirely and nothing else is diminished.

## What the API key actually is

WebQuery does not use a password. It uses an **API key**, and that key carries full server administration rights.

A self-hosted server prints one for `serveradmin` exactly once — on its very first startup ever, in a log block titled "Server Query Admin Account created". Miss it and you generate a new one with `apikeyadd`; there is no way to read the original back.

Store it like a root password. The manager encrypts it at rest (see `ENCRYPTION_KEY` in [Configuration](Configuration)) and never sends it back to your browser, which is also why credential fields appear blank when you edit a connection later — they show `(unchanged)` and keep what is stored if you leave them empty.

## After the connection works

1. **Create your admin account** at `/setup` — there are no default credentials by design
2. **Add users** if others need access, with the role that fits: Viewer, Bot Operator or Music Operator, each scoped to the servers you assign. See [Users and Roles](Users-and-Roles)
3. **Consider a Bot Identity** (Settings → Connections → Bot Identity) before building bot flows, so automated actions appear under their own name in TeamSpeak's logs instead of sharing yours
4. **Enable two-factor authentication** under Settings → Account if this installation is reachable from the internet

New to TeamSpeak's permission system? [Permissions](Permissions) explains the five layers and which one wins — that is where most administration time gets lost.

***
v0.5, last edited 17.09.2026
