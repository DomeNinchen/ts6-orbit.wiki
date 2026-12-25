# Getting Started

Getting the containers running takes about two minutes — the [README's Quick Start](https://github.com/DomeNinchen/ts6-orbit#quick-start-docker) has the exact commands. Starting from a fresh server? [Install on Debian 13](Install-on-Debian-13) walks through everything from the first login, Docker included.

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

There is one exception: the **music bots** need no WebQuery. They connect as ordinary TeamSpeak clients, so a connection added **without an API key** still runs them — and offers only the pages that don't need WebQuery. That is meant for rented servers whose host gives out no query access; see [Setup: elsewhere or rented](Setup-Remote-or-Hosted#1-enable-webquery-on-the-teamspeak-server).

## Why SSH is optional, and what you lose without it

**Three things need SSH:**

* **bot flows triggered by server events or by a chat command** — a client joining, leaving or moving between channels, or a message written in a channel;
* **live events in the [Query Console](Query-Console#live-events)**;
* **the [Files](Files) page, the [Icons](Icons) page and the icon picker**, because WebQuery has no file-transfer commands.

Everything else runs over WebQuery alone: the permission editor, groups, clients, channels, bans, the rest of the Query Console, music bots (including their own `!play`-style chat commands), video streaming, and bot flows triggered by schedules or webhooks.

The reason is structural rather than arbitrary. WebQuery is request/response: the manager can ask questions and issue commands, but the server has no way to push an event back over it, and it has no file-transfer commands at all. Subscribing to events needs a connection that stays open, which is what SSH ServerQuery provides.

So if you never want event-driven automation, a live event feed or a file browser, you can skip SSH entirely.

Two things work without SSH but are better with it. The first is the [server widgets](Widgets): without an SSH login they leave out the pictures that lie on the TeamSpeak server: the [channel icons](Widgets#channel-icons), the server group icons and the [channel banners](Widgets#channel-banners) stored there. The second is the [Connection Journal](Connection-Journal#teamspeak). With an SSH login it listens to the server's live events and misses no join, however short, and every leave comes with the reason TeamSpeak gave. Without one it asks the server who is there every 15 seconds, so a visit shorter than that is not seen and a leave has no reason.

## What the API key actually is

WebQuery does not use a password. It uses an **API key**, and that key carries full server administration rights.

A self-hosted server prints one for `serveradmin` exactly once — on its very first startup ever, in a log block titled "Server Query Admin Account created". Miss it and you generate a new one with `apikeyadd`; there is no way to read the original back.

Store it like a root password. The manager encrypts it at rest (see `ENCRYPTION_KEY` in [Configuration](Configuration)) and never sends it back to your browser, which is also why credential fields appear blank when you edit a connection later — they show `(unchanged)` and keep what is stored if you leave them empty.

## After the connection works

1. **Create your admin account** at `/setup` — there are no default credentials by design
2. **Add users** if others need access, with the role that fits: Server Admin, Moderator, Bot Operator, Music Operator or Viewer, each scoped to the server connections and virtual servers you assign. See [Users and Roles](Users-and-Roles)
3. **Consider a Bot Identity** (Settings → Connections → Bot Identity) before building bot flows, so automated actions appear under their own name in TeamSpeak's logs instead of sharing yours
4. **Enable two-factor authentication** under Settings → Account if this installation is reachable from the internet

New to TeamSpeak's permission system? [Permissions](Permissions) explains the five layers and which one wins — that is where most administration time gets lost.

***
v0.14, last edited 25.12.2026
