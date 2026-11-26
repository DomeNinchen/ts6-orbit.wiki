# Clients

The **Clients** page lists everyone who is connected to the selected virtual server right now, and is where they are poked, kicked, banned, moved and described. Everyone with access to the server can look at the list; poking, kicking, banning and moving need the Moderator role or higher, describing needs Server Admin or Admin. A role sees only the actions it may use — see [Users and Roles](Users-and-Roles#what-each-role-sees).

For people who are *not* connected at the moment — or never were again — see the [Client Database](Client-Database). For a waiting line in a support channel, see the [Support Queue](Support-Queue).

## The list

- **Who is listed:** the clients that are connected as ordinary TeamSpeak clients. That includes other bots and this app's own [music bots](Music-Bots), because to the server they are clients like anyone else. ServerQuery connections (this app's own among them) are left out; the [Channels](Channels#the-tree) page shows those, with a *Query* badge.
- **Columns:** nickname, country (as TeamSpeak reports it), how long the client has been idle, and a status — *Away*, *Muted* (microphone or speakers muted) or *Active*.
- **The header counts** the clients online, and the **search** field narrows the list by nickname.
- **The list refreshes itself every 10 seconds.** There is nothing to reload.

## One client

The **⋯** menu at the end of a row offers up to three things, depending on the role:

| Action | What it does |
|---|---|
| **Poke** | Opens a small dialog for a message and sends it to that client as a poke — the pop-up window TeamSpeak shows. An empty message is not sent. |
| **Kick from Server** | Removes the client from the server straight away, with the reason *Kicked by admin*. The client can reconnect at once. |
| **Ban (1 hour)** | Bans the client for one hour, with the reason *Banned by admin*. |

Both the kick and the ban act immediately and **do not ask for confirmation**. For another duration or reason, use the bulk actions below, or the [Bans](Moderation#bans) page.

## Several clients at once

A role that may act on clients gets a checkbox in front of every row. Tick some and a bar appears above the list with the number selected and the actions that role may use; **Clear** drops the selection.

| Action | What you set |
|---|---|
| **Move** | The target channel, picked from the server's channels. All selected clients are moved there. |
| **Kick** | An optional reason, which the kicked clients are shown. |
| **Ban** | The duration **in seconds** (`0` is permanent — the default is 3600, one hour) and an optional reason. |
| **Describe** | A description of up to 200 characters, written to the *description* field of every selected client. The button stays disabled while the text is empty. |

With more than one client selected, the dialog first checks the action: the button reads **Check**, and the dialog then shows how many clients would be handled and which would be skipped, and why. Nothing has happened yet at that point; the next click runs the action. If every client would be skipped, the button stays disabled. Changing the target channel of a move drops the check, so it runs again.

Each selected client is handled on its own, so one that cannot be acted on does not stop the others (up to 500 clients per action). If everything went through, a short message says so; otherwise a window shows how many were done and lists every client that was skipped or failed, with the reason: no longer connected, already in the target channel, protected, or TeamSpeak's own error message.

A ban made here is TeamSpeak's own ban of a connected client: you choose the duration and the reason, but not which rules it creates. If you want to choose whether the ban covers the unique ID, the nickname or the last IP address, ban from the [Client Database](Client-Database#banning) instead, which offers that choice.

## Protected clients

A client in a server group an admin marked as **protected** ([Server and Channel Groups](Server-and-Channel-Groups#protected-groups)) can only be kicked, banned or moved by an admin. A Moderator or Server Admin gets a message naming the client instead, and nothing happens; in a selection, such a client is skipped and listed as protected in the result window, while the others are handled. Poking stays possible.

***
v0.7, last edited 26.11.2026
