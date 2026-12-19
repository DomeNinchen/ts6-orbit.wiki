# TS6 Orbit Wiki

![TS6 Orbit](https://github.com/DomeNinchen/ts6forkmanager/raw/main/docs/logo.png)

**Beyond Server Management.** Until December 2026 the project was called *TS6 Manager Fork*; it is still based on [clusterzx/ts6-manager](https://github.com/clusterzx/ts6-manager).

A web interface for administering TeamSpeak servers. This wiki explains **how to actually use it**, and why some things behave the way they do.

The [README](https://github.com/DomeNinchen/ts6forkmanager) is the short version — what this is and how to get it running. Everything longer lives here.

## Where do I go for what?

| I want to… | Go to |
|---|---|
| Install it on a fresh Linux server, step by step | [Install on Debian 13](Install-on-Debian-13) |
| Install it and connect my TeamSpeak server | [Getting Started](Getting-Started) — then [same machine](Setup-Same-Machine) or [elsewhere / rented](Setup-Remote-or-Hosted) |
| See my server's live stats, bandwidth and ping at a glance | [Dashboard](Dashboard) |
| Hide, move or resize the tiles on my dashboard | [Dashboard → Arranging the tiles](Dashboard#arranging-the-tiles) |
| See who is connected right now, and kick, ban, move or poke them | [Clients](Clients) |
| Run a support waiting room where people line up and supporters take the next one | [Support Queue](Support-Queue) |
| Let ordinary TeamSpeak users sign in with their TeamSpeak identity and see their own profile | [Self-Service Portal](Self-Service-Portal) |
| Control the server from a private Telegram chat | [Telegram Bot](Telegram-Bot) |
| Look up every client the server has ever seen, ban or delete a profile, change group memberships in bulk, export the list | [Client Database](Client-Database) |
| Give someone access without making them an admin, or turn on two-factor authentication | [Users and Roles](Users-and-Roles) |
| Understand why a permission isn't doing what I expect | [Permissions](Permissions) |
| Find out why one client can't kick, ban, move or poke another | [Permissions → Why?](Permissions#why) |
| Create, copy, edit, move or delete channels, or give one an icon | [Channels](Channels) |
| Work on server or channel groups, copy them between servers | [Server and Channel Groups](Server-and-Channel-Groups) |
| Automate something (welcome messages, temp channels, cleanup) | [Bot Flows](Bot-Flows) |
| Share a flow with another manager, or update one imported from a file | [Bot Flows → Template files](Bot-Flows#sharing-flows-as-template-files) |
| Play music or stream video into a channel | [Music Bots](Music-Bots) |
| Put a live server status banner on my website or forum, or give my community a public server page | [Server Widgets](Widgets) |
| Manage bans, read complaints, send an offline message | [Moderation](Moderation) |
| Give server groups for active time on the server, in tiers, with a ranking of who collects how fast | [Rank System](Rank-System) |
| Notice when many clients join at once (a raid), get told in TeamSpeak and act on it | [Raid Protection](Raid-Protection) |
| Browse, upload and download the files of a channel | [Files](Files) |
| Manage the server's icon pool | [Icons](Icons) |
| Hand someone admin rights, or set up a temporary server password | [Tokens and Passwords](Tokens-and-Passwords) |
| Start, stop or create virtual servers, or change instance and server-wide settings | [Virtual Servers and Instance](Virtual-Servers-and-Instance) |
| Back up, restore or reset a virtual server | [Server Maintenance](Server-Maintenance) |
| Run any ServerQuery command, or watch what happens on a server live | [Query Console](Query-Console) |
| Read the TeamSpeak server's own log | [Server Logs](Server-Logs) |
| See who signed in to the web interface and who joined a TeamSpeak server, from which address and country, who is trying passwords, and ban an address | [Connection Journal](Connection-Journal) |
| See who changed what through the web interface, with which values and result, and who tried more than their role allows | [Change Log](Change-Log) |
| Back up this app's database now or on a schedule, test a backup, download it, or restore one | [Backups](Backups) |
| Change the theme, the accent colour or the language | [Themes and Appearance](Themes-and-Appearance) |
| Jump to any page, settings tab, client, channel, group, flow or music bot by typing its name (Ctrl+K) | [Themes and Appearance → Finding a page quickly](Themes-and-Appearance#finding-a-page-quickly) |
| Find a setting, schedule restarts, or check whether an update is out | [Administration](Administration) |
| Find out why something silently isn't happening | [Troubleshooting](Troubleshooting) |
| Look up an environment variable | [Configuration](Configuration) |
| Put it behind a reverse proxy | [Deployment](Deployment) |
| Know what the interface loads and stores in a browser, or switch the storage notice | [Privacy and Hosting](Privacy-and-Hosting) |
| Work on the code itself | [Development](Development) |

**If you read only one page, make it [Tips and Pitfalls](Tips-and-Pitfalls).** It collects the things that cost people the most time — behaviour that looks like a bug but isn't, and a few places where TeamSpeak's own documentation is wrong.

## What this fork is

It started as a fork of [clusterzx/ts6-manager](https://github.com/clusterzx/ts6-manager), because of a persistent video-streaming stutter that was never resolved upstream and a set of untriaged security findings. Both were fixed here, and it has grown well past that since — a bot flow engine, music bots with video streaming, SSO, two-factor authentication, role-based access, and a considerably deeper permission editor.

The [Changelog](https://github.com/DomeNinchen/ts6forkmanager/blob/main/CHANGELOG.md) documents every user-visible change in the order it shipped, including the reasoning behind the more unusual decisions; each finished month also appears under [Releases](https://github.com/DomeNinchen/ts6forkmanager/releases).

## The shape of the thing

Three containers, which is worth knowing when something breaks:

* **backend** — talks to your TeamSpeak server, runs the bot flow engine and the music bots, holds the database
* **frontend** — the web interface you log into
* **sidecar** — a small Go service that handles WebRTC video streaming only. If you never stream video, it simply sits idle

Your TeamSpeak server itself is *not* part of this. It runs wherever it runs; this app connects to it over its query interface like any other admin tool would.

## A note on permissions

TeamSpeak's permission system is the single most confusing part of administering a server, and it is where this app can help the most — but only if you understand the model. The [Permissions](Permissions) page explains the five layers and, crucially, **which one wins when two of them disagree** — including the `skip` and `negate` flags, which are easy to miss and change the outcome completely.

***
v0.32, last edited 19.12.2026
