# Bot Flows

> 🚧 This page is still being written.

Bot flows automate things on your TeamSpeak server: a trigger fires, and a chain of actions runs.

Planned content:

* **Triggers** — TeamSpeak events, cron schedules, webhooks, chat commands
* **Actions** — kick, ban, move, message, poke, channel create/edit/delete, HTTP requests, WebQuery commands, counting online clients, list add/remove
* **Flow control** — conditions, variables, delays, the Loop node, and optional error outputs that let a flow carry on when an action fails
* **Placeholders** — the templating system, its filters, and the expression helpers `hasGroup()` and `count()`
* **The template gallery** — ready-made flows including Welcome Message and Private Channel Creator
* **Bot Identity** — giving automated actions their own name in TeamSpeak's logs

Three things worth knowing before you start, covered in [Tips and Pitfalls](Tips-and-Pitfalls): a new flow is **disabled** until you switch it on, event triggers need **SSH** configured on the connection, and a stored WebQuery result is always a **list** even for single-row commands.

***
v0.2, last edited 17.09.2026
