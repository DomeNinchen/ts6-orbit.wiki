# Dashboard

The dashboard is what you land on after logging in and picking a server. It's a read-only overview — nothing here changes your TeamSpeak server, it only reports on it — so every role, down to Viewer, can see it for the servers they're assigned.

## What it shows

The dashboard is made of twelve **tiles**, and every user can arrange them for themselves (see [Arranging the tiles](#arranging-the-tiles)). Out of the box they are:

- **Server monitoring** — the server at a glance in one card: its name with the [status](#online-or-offline), online users against the slot limit, server version, platform, channels, uptime, and the **ping** with its target and a chart of [the last 20 minutes](#the-20-minute-history). The figures are the ones `serverinfo` reports, refreshed every 10 seconds. Which clients count as online can be narrowed by an admin, see [Who counts as online](#who-counts-as-online); for the ping see [what "ping" actually measures](#what-ping-actually-measures), it's real network reachability, not the number TeamSpeak calls "ping".
- **Online users**, **Channels**, **Uptime** and **Ping** — the same figures as four single tiles. They start switched off because the server monitoring tile already shows them; switch them on under **Customise** if you prefer them.
- **Users, last 24 hours** — how many users were on the server over the past day; see [History over days and weeks](#history-over-days-and-weeks).
- **Bandwidth** — incoming and outgoing bytes per second, as a chart of [the last 20 minutes](#the-20-minute-history).
- **Server capacity**, and the **bot flows** of this server (that tile only appears when the server has any).
- **Music bots** — the [music bots](Music-Bots) of this server with their status and the current title (from backend 4.18.0 and frontend 4.24.0). A click on a bot opens its settings. The tile is only there for roles that may manage music bots, and only when the server has any. The status can be up to 15 seconds old.
- **Support** — waiting clients, available supporters and the longest current wait of the [support queues](Support-Queue), one line per queue when there are several, refreshed every 10 seconds. It only appears while the virtual server has a queue switched on, and only for users who may see the server's client list.
- **Online by group** — who is connected from the server groups you pick, with their channel; see [Online by group](#online-by-group).

Whoever may manage embed widgets (by default only Admin) also has an **Embed widgets** button in the header, with a single server as well as with [All servers](#all-servers-at-a-glance) (from frontend 4.26.0). It manages the embeddable [widgets](Widgets) for other websites — a separate feature that has nothing to do with the dashboard's own tiles.

## All servers at a glance

The server selector's first entry on this page, **All servers**, shows every virtual server you may use, on every connection, side by side. Each gets a small panel with its status, online users and slots, channels, uptime, ping and server version, refreshed every 10 seconds.

- **Click a server's name** to open its own dashboard with all its tiles. The selector then stands on that server.
- **Servers that are offline come last**, with the reason instead of figures; see [Online or offline](#online-or-offline). They return to their place by themselves.
- **Every connection is asked on its own.** A slow or unreachable TeamSpeak server keeps only its own panel waiting, never the others.
- **You only see servers you were given access to**, the same ones the selector lists. Connections without WebQuery access have no figures and so no panel.
- The [online-count filter](#who-counts-as-online) of each server applies here too.
- **The choice is remembered.** Pages that need a single server keep using the last one you selected, and back on the dashboard **All servers** is still on until you pick a server there.

## Online or offline

Next to the server's name the dashboard shows whether the server is **Online** or **Offline**; the **Server monitoring** tile shows the name and the status as well. It is checked every 10 seconds together with the figures.

**Offline** means one of two things, and the notice below the name says which:

- **Connection failed** — the TeamSpeak server doesn't answer: it is down, or the manager can't reach it with the address and port of the connection.
- **Virtual server is stopped** — the TeamSpeak server itself answers, but the selected virtual server isn't running.

While the server is offline the notice takes the place of the tiles, so you never look at outdated figures. You don't have to reload: once the server is back, the dashboard returns by itself.

A **Connection failed** without a status next to the name means the manager can't tell. Either your browser doesn't reach the manager's own backend, or the TeamSpeak server answers but refuses the request, for example because of a revoked API key.

## Arranging the tiles

**Customise** in the dashboard's header opens a customise mode that lists every tile, hidden ones included, at its own width. For each tile you can:

- **change its place** — drag it by its handle (mouse or touch) or use the arrow buttons. It works from the keyboard too: focus the handle, press space or enter to pick the tile up, move it with the arrow keys, drop it with space or enter, or cancel with escape;
- **show or hide it** with the eye button;
- **set its width** to a third, two thirds or the whole row. On a narrow screen such as a phone every tile takes the whole width anyway, in the same order. At a third the **Server monitoring** tile gets tall, so it sits best next to another tall tile.

Nothing changes until you press **Save**; **Cancel** throws the changes away. **Reset** puts the built-in layout back into the customise mode, and saving that removes your own layout, so from then on you simply follow the default again.

The layout belongs to your **user account**, not to the browser: it is the same on every device you sign in with, it survives clearing the browser's data, and every user has their own. It is one layout for all servers, not one per server. Every role can arrange its own dashboard — it only decides which tiles that user sees and where, never what a role is allowed to see. A tile that a later version adds shows up at the end of a saved layout, usually visible, so it doesn't go unnoticed; hide it if you don't want it.

In the **Lounge** layout (see [Themes and Appearance](Themes-and-Appearance#layouts)) the dashboard opens with a sentence that already says the online users, uptime, channels and ping, so the four tiles with those numbers are not shown there. The customise mode marks them with *In the sentence* and locks their show/hide button; in the **Cockpit** layout they behave as described above. For the same reason **Server monitoring** starts switched off in Lounge, but you can switch it on there. A saved layout applies in both.

## Height of a tile

**Online by group**, **Bot Flows**, **Music Bots** and **Support** grow with what they list, and a long one stretches the tiles next to it. The arrow button in the header of each of them sets its height:

- **Automatic** — as tall as its content (this is where every tile starts);
- **300, 450, 600 or 800 px**, or **Custom** with a value from 200 to 2000 px — the list scrolls inside the tile;
- **Fill the window** — the tile uses the free space down to the bottom of the window, follows the window's size and scrolls inside. A tile further down the page, with hardly any space left below it, becomes as tall as the window instead, so it fills it once you scroll there.

The height is saved right away, per tile and to your **user account**, so it is the same on every device and other users keep theirs. The other tiles have content of a fixed size and no such button. The [channel tree](Channels#the-tree) and the pages Files, Icons, Permissions and Server Groups have the same setting.

## Who counts as online

By default the online-users number counts every connected client except ServerQuery logins. Admins can narrow that per virtual server with the **Online count** button in the dashboard's header:

- **server groups** — clients in any of the ticked groups are not counted (handy for a bot or AFK group);
- **this manager's music bots** — a switch that leaves them out without needing a group for them.

The choice applies to the **Server monitoring** and **Online users** tiles and the Lounge sentence, for every user, on that virtual server. **Server capacity** keeps counting every connected client, because they occupy a slot either way, and the [history](#history-over-days-and-weeks) is not filtered. The public [widgets](Widgets#who-counts-as-online) have a separate setting of their own.

## Online by group

The **Online by group** tile lists who is connected from the server groups you choose, for example your admins and moderators. Its gear button opens the choice: tick the groups and set how many members each one lists (five unless you change it). The rest of a group shows as *+N more*, and every listed member comes with the channel they are in. The tile refreshes every 10 seconds.

An icon in front of each name shows the same status as the [channel tree](Channels#clients-in-the-tree): active (green circle), away (moon, with the away message when you point at it) or idle (clock). A small icon after the name marks a muted microphone or muted speakers. When someone counts as idle follows your own **Idle after** setting on the Channels page (five minutes unless you change it).

- The choice belongs to **your account** and to **one virtual server**, because server groups differ from server to server. Other users pick their own.
- It follows the same rule as the online count: ServerQuery logins never appear, and this manager's music bots stay out when the online count leaves them out. A group you pick explicitly is always shown, even if the online count ignores it.
- Someone in several of your groups appears under each of them.
- The tile is only offered to roles that may see the server groups.

## The 20-minute history

The bandwidth and ping charts always show the **last 20 minutes the moment you open the page** — they don't start empty and fill in while you watch. Point at the ping chart to see the exact value and time of each measurement; one that got no answer is a gap in the line, marked `timeout`, not a 0.

That's because the backend measures every *running* virtual server continuously, on its own, from the moment it starts — whether or not anyone has a dashboard open. It takes a sample every 30 seconds, re-checks every couple of minutes which virtual servers are actually online (so one you start later is picked up without restarting the backend), and stores the samples in its database. Because they're in the database and not just in memory, the history is still there right after a backend restart or a deployment, instead of being wiped every time the container restarts.

The window is exactly 20 minutes: older samples are pruned as new ones arrive, so this never grows into a long-term archive. At a 30-second cadence that's about 40 points per virtual server. If you want a finer or longer graph, the sampling interval and retention window are the two knobs, in the backend's `bandwidth-sampler.ts`. For the **number of users, the bandwidth and the ping** over days or weeks there is a separate long-term view, described [next](#history-over-days-and-weeks).

## History over days and weeks

The dashboard's bandwidth and ping charts only look 20 minutes back. For anything longer, the backend keeps four things per virtual server: the **number of users**, the **bandwidth**, the **ping** and the **connection quality** of the voice clients. The **Users, last 24 hours** tile on the dashboard shows the past day of the user count (every role that can see the server sees it; admins also get a **More in History** link); **Statistics → History** shows all four for a day up to a month (admins only, like the rest of the Statistics page), picked with the **Users | Bandwidth | Ping | Connection quality** buttons at the top (your last choice is remembered in your browser). Both follow the server and virtual server you've selected at the top of the page, and the tile is drawn exactly like the tab's user chart — just compact, without legend or controls, and with the time zone you last chose on the tab.

- **Range:** the last 24 hours, 3, 7, 14 or 31 days. The line is the average per time slot, with the peak as a faint area behind it and a dashed 24-hour average on top; hover to see the average, peak and minimum for a slot. Saturdays are shaded grey and Sundays red. A bar above the chart shows the current user count, the peak and when it happened (as "13 of 32 slots" when the slot limit at that moment is known), the average, availability, and when the last measurement was taken.
- **Slot limit:** the **Slot limit** switch on the History tab (off by default, remembered in your browser) draws the server's slot limit as a dashed step line and lets the axis reach up to it, so you can see how close the users came. The limit is stored with every measurement, so a change you made shows up as a step. Measurements from before the limit was stored have none, and the switch is disabled, with an explanation, for a time range that has no limit at all.
- **Time zone:** switch between your browser's own time zone and UTC. Day boundaries, weekends and the axis labels all follow the choice, and it's remembered in your browser.
- **Bandwidth:** download and upload as two lines, each with its peak as a faint area behind it and a dashed 24-hour average, on an axis in the unit that suits the traffic (B/s, KB/s, MB/s). The average is **exact**: it is calculated from the difference of the server's own byte totals over the time it covers, so nothing between two measurements is missed. The peak is the highest single reading (one every 30 seconds) and therefore only a lower bound for the real peak. File transfers are counted separately by TeamSpeak and are not included. The bar above the chart shows the latest rate, the peak with its time, the average and the data volume of the selected range. While a virtual server is stopped the chart has no line, and the one data point in which a restarted virtual server's counters began again from zero is left empty rather than drawn wrong.
- **Ping:** the mean with the lowest and highest value of each point, measured as a TCP connect to the connection's ping target (shown in the chart heading; see [what "ping" actually measures](#what-ping-actually-measures)). A ping that gets no answer is a **timeout**: it is marked in red along the top edge of the chart, counted in the tooltip and in a *Timeouts* figure, and never averaged in as 0 ms.
- **Connection quality:** what TeamSpeak itself reports about its voice connections — the packet loss of speech (the main line) and of all packets (a thin dashed line), in percent on the left axis, and the average ping of the connected voice clients on the right axis. Music bots are voice clients and count too. The bar above the chart shows the latest values, the highest speech loss with its time, the averages and the highest client ping. The figures come from the same reading as the bandwidth, so TeamSpeak is not asked anything extra. While no voice client is connected TeamSpeak has nothing to report: that time stays empty (the tooltip says so) instead of looking like a perfect 0 %. Right after clients connect, TeamSpeak needs a few seconds before its first measurement and reports 0 until then.
- **A gap is never drawn as zero.** While measuring, the backend records *why* it couldn't measure anything: **red** means the server could not be reached, **hatched grey** means that virtual server was stopped, and **plain empty** means nobody was measuring (the backend itself wasn't running, or recording was switched off). A server that answers but refuses the request (a revoked API key, say) is logged but not drawn as an outage. A real "nobody online" is a genuine 0 on the line. The bandwidth and ping charts use the same marks.
- **Who counts as a user:** the same figure as on the [Virtual Servers](Virtual-Servers-and-Instance#virtual-servers) page, all connected clients minus the ServerQuery connections. Other bots, including this app's own music bots, count like any client; the [online count](#who-counts-as-online) setting does not apply to the history.
- **Recording and storage:** the backend records from the moment it starts, once a minute by default, and keeps 32 days. (Bandwidth and ping are still measured every 30 seconds, as for the dashboard; the interval is how often they are folded into one data point.) Both are settings in the **Recording** card at the bottom of the History tab (every 30 seconds to 5 minutes; 7 to 365 days). A month at the defaults is about 9 MB per virtual server (user count, bandwidth and ping together, measured before the connection quality was added, which stores a few more numbers per data point). Shortening the retention deletes the older history straight away, after a confirmation. Every connection is recorded by default; to leave one out, switch off **Record history** when you edit it (Settings → your connection) — what was already recorded is kept.

The dashboard itself still shows only the last 20 minutes of bandwidth and ping; the longer view is on the History tab.

## What "ping" actually measures

The ping value is **real network reachability of your server's host** — the backend opens a TCP connection to it and times how long that takes, showing `timeout` if it can't connect at all. This is deliberately *not* TeamSpeak's own `virtualserver_total_ping`, which is an average over the clients currently connected and reads as a meaningless `0` whenever nobody happens to be online. That TeamSpeak figure, the ping of the connected clients, has its own place in the **Connection quality** chart of the [History tab](#history-over-days-and-weeks), where times without clients stay empty.

By default it times a connection to the same host the manager already uses to reach the server. If that host is an internal or Docker-network address that doesn't represent what your users actually connect to, set a separate **ping target** on the server connection (Settings → your connection) — for example your server's public hostname — and the dashboard will measure reachability of *that* instead, without affecting any of the manager's own connections.

**Worth knowing:** because measurement runs continuously, the configured ping target is contacted every 30 seconds around the clock, even when no dashboard is open. That's a steady, tiny stream of connections you may notice in a firewall or connection log — it's the dashboard history being kept current, not something probing your server. The History tab's ping chart is made from these same measurements; it adds none.

## Statistics vs. the Dashboard

There's a separate **Statistics** page, and it answers a different question. The Dashboard is about *virtual servers* — the one you've selected, or each of yours with [All servers](#all-servers-at-a-glance). Statistics is **instance-wide**: how many virtual servers are online out of the total, combined users and channels across all of them, the instance uptime, and current bandwidth for the whole instance. Use the Dashboard for day-to-day watching of a server, Statistics for the health of the whole TeamSpeak instance at once. Statistics also has the **History** tab, the long-term view of a server's user count, bandwidth, ping and connection quality described [above](#history-over-days-and-weeks).

### All servers on the Statistics page

With **All servers** in the selector the Statistics page shows every server below the other, each in a frame with its name and [status](#online-or-offline):

- **Overview** has one frame per *connection*, because its figures describe the whole TeamSpeak instance.
- **Virtual Servers** and **History** have one frame per virtual server. Under History you choose the figure, the range and the time zone once, and it applies to all charts, which makes servers easy to compare.
- **Click a name** to open that server alone; you stay on the same tab.
- **Servers that are offline come last.** Their recorded history is still shown, since it comes from the manager's own database. Only a connection that hasn't answered since you opened the page shows just the notice.

## Prometheus and other monitoring tools

The manager does not offer a Prometheus metrics endpoint; its figures are meant to be read on the Dashboard and the Statistics page. If you need one, it can be added on request: open an issue.

***
v0.22, last edited 25.12.2026
