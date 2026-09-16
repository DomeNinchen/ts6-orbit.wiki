# Troubleshooting

> 🚧 This page is still being written.

Start with [Tips and Pitfalls](Tips-and-Pitfalls) — most "this is broken" reports turn out to be documented behaviour listed there.

## When something silently does nothing

**Settings → Debug** has runtime logging toggles that need no restart and no environment variable:

* **ServerQuery Debug** logs every command sent to your TeamSpeak server and the raw response or error. This is the fastest way to find out why a bot flow isn't doing what you expect — it shows the actual command and TeamSpeak's actual answer
* **Voice Bot** and **Rank Check** logging cover the music bots and automatic ranking respectively

Read the output with `docker compose logs -f backend`.

## Planned content

* Connection problems and what each error actually means
* Bot flows that don't fire, and how to tell a trigger problem from an action problem
* Music bot connection and playback issues
* Video streaming: when the sidecar is the problem
* Reading the server log viewer

***
v0.2, last edited 17.09.2026
