# Support Queue

The **Support Queue** page turns a TeamSpeak channel into a waiting room with a real line: whoever enters it gets a fixed place, everyone sees how long each client has waited, and a supporter takes the next client, either inside TeamSpeak or with one click in the web interface. Each visit becomes a *case* that ends up in the list of recent cases. A virtual server can have several queues, for example one for technical questions and one for everything else, each with its own channel and supporters.

The queue works over the normal WebQuery connection. It needs neither an SSH login nor a bot flow: the manager looks at the client list every few seconds and moves each case along from what it sees.

## Setting it up

An admin opens **Support Queue** and clicks **Add queue**. Every queue gets its own tab on the page; **Settings** opens the queue of the tab you are on. A channel can be the waiting channel of one queue only. A supporter can be in the supporter groups of several queues and then counts, and is poked, in each of them.

| Setting | What it does |
|---|---|
| **Name** | Shown on the tab, on the [dashboard](Dashboard) and in [bot flows](Bot-Flows), for example *Technical* or *General*. A queue set up before there were several is called *Support* until you rename it. |
| **Queue switched on** | Off stops the queue; open cases end. |
| **Waiting channel** | The channel people join to ask for help. Picking another channel ends the open cases. |
| **Supporter groups** | Members of any of these server groups are supporters. They are never queued themselves. |
| **VIP groups** | Members of any of these server groups wait before everyone who is not; see [How a case moves](#how-a-case-moves). |
| **AFK channels** | A supporter sitting in one of these does not count as available and takes nobody there. |
| **Grace period** | How long a client may be gone (disconnected, in another channel) and keep their place. Default 60 seconds. |
| **Queue clients while no supporter is available** | Off: nobody is queued until a supporter is available. |
| **Room name / Room type** | The room **Take** creates. `{client}` and `{supporter}` are filled in; temporary rooms disappear once they are empty. |
| **Messages** | What waiting clients and supporters are told; see [Messages](#messages). |
| **Keep finished cases for … days** | How long the recent cases and the statistics reach back. Default 90 days; one value for every virtual server. |

**Delete queue** at the bottom of the dialog removes the queue after a confirmation, together with all its cases and therefore its statistics. Clients waiting in the channel simply stay there. To keep the history, switch the queue off instead.

If an enabled bot flow reacts to the same channel, for example one built from the **Support System** [template](Bot-Flows#the-template-gallery), the dialog warns about it. Both would act on the same client (the template creates a room and pokes the supporters, the queue lines the client up), so switch the flow off or use another channel for one of them.

## How a case moves

| State | Meaning |
|---|---|
| **Waiting** | In the waiting channel, with a position. |
| **In progress** | Taken: the client is in a channel with a supporter, or was taken on the page. |
| **Done** | Taken and finished: the client has not been with a supporter for longer than the grace period, or left the server. |
| **Cancelled** | Ended before anyone took it: the client stayed away longer than the grace period, or was removed on the page. |

- **Order:** members of a VIP group first, then everyone else; within each part by arrival. Someone who gets or loses a VIP group while waiting moves at once; nobody is told when they slip back a place. A client who briefly disconnects or wanders off and comes back within the grace period keeps the place; after that, coming back is a new case at the end of the line. Clients are recognised by their identity, not by their connection number.
- **Taken in TeamSpeak:** a supporter pulls the waiting client into their own channel (or the client joins the supporter). A supporter walking into the waiting channel takes nobody, because with several people waiting it would not be clear whom. If several supporters are in that channel, the case counts for each of them.
- **Who counts as available:** a supporter who is online, not marked *away* and not in an AFK channel.

## Messages

The queue talks to people through TeamSpeak, under the bot identity of the connection if one is set up:

| Who | When | Default |
|---|---|---|
| The waiting client | On entering: a private message with the position. Once 10 clients have been taken, it adds the usual waiting time (the middle value of the last 50 waits, the same for every position). While no supporter is available, a different text says so. | On |
| The waiting client | When a supporter takes them, with the supporter's name. | On |
| The waiting client | The position again every few minutes while waiting. | Off |
| The available supporters | A poke for each new client. If no supporter is available, the poke goes out as soon as one is. | On |
| The available supporters | One more poke when a client has waited longer than the set minutes. | Off |

All texts can be changed under **Settings → Messages**, with placeholders such as `{client}`, `{position}`, `{waiting}`, `{estimate}`, `{supporter}` and `{waited}` (the dialog shows which ones each text knows). The texts are English until you change them; TeamSpeak cuts pokes at 100 characters.

When many people arrive at once, the queue sends at most 10 messages or pokes per round and the rest in the next rounds, so TeamSpeak's flood protection is not triggered; the last of a large rush may hear from the queue a little later. Nobody gets the same message twice, also not after a restart.

## On the page

- One tab per queue with the number of clients waiting (the tab is part of the address, so a link or a reload opens the same queue); everything below belongs to that queue.
- The waiting clients in order with their waiting time, then the cases in progress and who is with whom. VIPs are marked. The page refreshes itself every few seconds.
- *at least* in front of a waiting time means the client was already there when the queue started watching (after switching it on, or after the backend restarted), so the real arrival is unknown.
- *gone for* shows a client who is currently away and within the grace period.
- The supporters available right now, and when the server was last checked.
- **Recent cases:** when each client arrived, how long they waited, who helped and how it ended.
- Times are shown in your own time zone.
- **Statistics** for the last 7, 30 or 90 days: number of cases, how many were taken or cancelled, the average and the longest wait, cases per supporter (a case with several supporters counts for each) and a line per day (by the day the client arrived, in your time zone). Waits count only clients whose arrival is known. With several queues the statistics can show this queue or all of them together; when the period has VIP cases, the average wait of VIPs and of the others is shown as well.

Users who may move clients also get the actions:

| Action | What it does |
|---|---|
| **Take** | Pick an available supporter; a room is created and the client and the supporter are moved into it. |
| **Remove** | After a confirmation, the waiting client leaves the queue and is moved to the server's default channel (staying in the waiting channel would queue them again). |
| **Mark done** | Ends a case in progress, for example when client and supporter stay together after the help is over. |
| **Bring back** | Only shown after a take failed and the client could not be moved back (see below): moves the client into the waiting channel and removes the room left from that try if it is empty. |

### When a take fails

If TeamSpeak refuses a step of **Take** (for example the manager's query login may not move that supporter), the take is undone: the client goes back into the waiting channel and keeps their place, and the room made for the case is removed again if nobody is in it. The message names the step that failed and what TeamSpeak answered, which usually points at a missing permission of the query login (or the bot identity, if one is set up). A second try reuses an empty room from the failed one instead of creating another.

If moving the client back fails as well, the case stays waiting and shows where the client was afterwards and whether the room still exists, with a **Bring back** action. Fix the cause first (the message names it), then bring the client back or take the case again. If nobody does, the case ends after the grace period like any client who left the waiting channel.

## On the dashboard and in bot flows

- The [dashboard](Dashboard) has a **Support** tile: waiting clients, available supporters and the longest current wait, one line per queue when there are several. It only appears while the virtual server has a queue switched on.
- [Bot flows](Bot-Flows) get a **Support Case Taken** trigger, which fires whenever a case is taken in TeamSpeak or on the page, and a **Queue for Support** action, which puts a client into a queue's waiting channel (for example from a chat command). Neither needs SSH.

## When TeamSpeak is not reachable

If the client list cannot be read (the connection is switched off, or the server does not answer), the page shows **The queue is paused** with the reason. Nothing moves, nobody is cancelled and no messages go out while it is paused. Once the server answers again the queue carries on from the real client list; the grace period for anyone who left meanwhile starts then.

A restart of the manager works the same way: open cases are kept, and whoever joined the waiting channel while it was down is added with an unknown arrival time.

## Who can do what

| | Needs |
|---|---|
| See the queue and the recent cases | The same right as the [client list](Clients) |
| Take, bring back, remove, mark done | The right to move clients (Moderator, Server Admin, Admin by default) |
| Add, set up and delete queues | Admin only |

Which web user took, removed or closed a case is shown only to users who may do that themselves. Take, remove, mark done and saving the settings appear in the [Change Log](Change-Log); a case moving along on its own does not, since it changes nothing on the server.

***
v0.4, last edited 14.11.2026
