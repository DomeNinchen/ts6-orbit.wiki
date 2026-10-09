# TS6 Manager Wiki

![TS6 Manager](https://github.com/DomeNinchen/ts6forkmanager/raw/main/docs/logo.png)

A web interface for administering TeamSpeak servers. This wiki explains **how to actually use it**, and why some things behave the way they do.

The [README](https://github.com/DomeNinchen/ts6forkmanager) is the short version — what this is and how to get it running. Everything longer lives here.

## Where do I go for what?

| I want to… | Go to |
|---|---|
| Install it and connect my TeamSpeak server | [Getting Started](Getting-Started) — then [same machine](Setup-Same-Machine) or [elsewhere / rented](Setup-Remote-or-Hosted) |
| See my server's live stats, bandwidth and ping at a glance | [Dashboard](Dashboard) |
| Give someone access without making them an admin | [Users and Roles](Users-and-Roles) |
| Understand why a permission isn't doing what I expect | [Permissions](Permissions) |
| Create, copy, edit, move or delete channels, or give one an icon | [Channels](Channels) |
| Work on server or channel groups, copy them between servers | [Server and Channel Groups](Server-and-Channel-Groups) |
| Automate something (welcome messages, temp channels, cleanup) | [Bot Flows](Bot-Flows) |
| Play music or stream video into a channel | [Music Bots](Music-Bots) |
| Put a live server status banner on my website or forum | [Server Widgets](Widgets) |
| Hand someone admin rights, or set up a temporary server password | [Tokens and Passwords](Tokens-and-Passwords) |
| Back up, restore or reset a virtual server | [Server Maintenance](Server-Maintenance) |
| Run any ServerQuery command, or watch what happens on a server live | [Query Console](Query-Console) |
| See who signed in to the web interface and who joined a TeamSpeak server, from which address and country, who is trying passwords, and ban an address | [Connection Journal](Connection-Journal) |
| Change the theme or accent colour | [Themes and Appearance](Themes-and-Appearance) |
| Schedule restarts, or check whether an update is out | [Administration](Administration) |
| Find out why something silently isn't happening | [Troubleshooting](Troubleshooting) |
| Look up an environment variable | [Configuration](Configuration) |
| Put it behind a reverse proxy | [Deployment](Deployment) |
| Know what the interface loads and stores in a browser, or switch the storage notice | [Privacy and Hosting](Privacy-and-Hosting) |
| Work on the code itself | [Development](Development) |

**If you read only one page, make it [Tips and Pitfalls](Tips-and-Pitfalls).** It collects the things that cost people the most time — behaviour that looks like a bug but isn't, and a few places where TeamSpeak's own documentation is wrong.

## What this fork is

It started as a fork of [clusterzx/ts6-manager](https://github.com/clusterzx/ts6-manager), because of a persistent video-streaming stutter that was never resolved upstream and a set of untriaged security findings. Both were fixed here, and it has grown well past that since — a bot flow engine, music bots with video streaming, SSO, two-factor authentication, role-based access, and a considerably deeper permission editor.

The [Changelog](https://github.com/DomeNinchen/ts6forkmanager/blob/main/CHANGELOG.md) documents every user-visible change in the order it shipped, including the reasoning behind the more unusual decisions.

## The shape of the thing

Three containers, which is worth knowing when something breaks:

* **backend** — talks to your TeamSpeak server, runs the bot flow engine and the music bots, holds the database
* **frontend** — the web interface you log into
* **sidecar** — a small Go service that handles WebRTC video streaming only. If you never stream video, it simply sits idle

Your TeamSpeak server itself is *not* part of this. It runs wherever it runs; this app connects to it over its query interface like any other admin tool would.

## A note on permissions

TeamSpeak's permission system is the single most confusing part of administering a server, and it is where this app can help the most — but only if you understand the model. The [Permissions](Permissions) page explains the five layers and, crucially, **which one wins when two of them disagree** — including the `skip` and `negate` flags, which are easy to miss and change the outcome completely.

***
v0.14, last edited 09.10.2026
