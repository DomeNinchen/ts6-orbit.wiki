# Music Bots

A music bot is a real TeamSpeak client this app connects to your server. You can run several per server, each with its own queue, volume and playback state.

## Which bots you see

The **Music Bots** page follows the server selector at the top (frontend 4.20.0 or later; before, it listed every bot regardless of the selector).

- **A single server** shows only the bots of that virtual server. A bot belongs to the virtual server whose voice port it connects to. A bot whose voice port is on none of the known virtual servers shows for every virtual server of its connection, so it can't get lost.
- **All servers** shows the bots of every server you may use. The bot lists in the tabs then name the server next to the bot.
- **Queue** and **Video** offer the same bots. **Library**, **Radio** and **Permissions** belong to the connection of the chosen server; with **All servers** each has its own server choice, starting with the last single server you had selected. **Playlists** shows the same list everywhere; with **All servers**, adding songs asks from which server.
- **New bots and templates** go to the chosen virtual server, with its voice port filled in. With **All servers** the dialog asks for the connection.
- **No bots, but there should be some?** The page says so when there are bots on other servers: choose **All servers** to see them.

## Chat commands

Once a bot is in a channel, anyone in that channel can control it by typing in the channel chat. This is how most people use it day to day — no web interface needed.

| Command | Description |
|---------|-------------|
| `!radio` | List available radio stations |
| `!radio <id>` | Play a radio station |
| `!play <url, search terms, or Spotify track link>` | Queue it, or start it if nothing is playing — it never cuts off a running track. Search terms are resolved via YouTube search, Spotify links via their public page |
| `!play` | Resume paused playback |
| `!queue <url, search terms, or Spotify track link>` (alias `!add`) | The same as `!play <url>`; the command also takes `show`, `remove <n>`, `play <n>` and `clear` |
| `!stop` | Stop playback — replies "Nothing was playing." if there wasn't any |
| `!pause` | Toggle pause and resume |
| `!skip` / `!next` | Next track in the queue |
| `!voteskip` | Vote to skip the current track; it is skipped once enough people in the channel voted — see [Voting to skip a track](#voting-to-skip-a-track) |
| `!veto` | Stop the running skip vote; no new votes until the next track. Closed by default, so only your [admin bypass](#command-permissions) groups can use it until you assign groups |
| `!prev` | Previous track |
| `!vol` (alias `!volume`) | Show the current volume |
| `!vol <0-100>` | Set the volume |
| `!np` (alias `!nowplaying`) | Show the current track |
| `!stream <url, search terms, or Spotify link> [preset]` | Start a video stream, or **queue behind one that is already running**; optional trailing `480p`, `720p` or `1080p` |
| `!streamqueue` | Show what is streaming and what follows, with who asked for each |
| `!streamskip` | Move on to the next queued video early |
| `!stopstream` | Stop the video stream, independently of audio playback |
| `!viewers` | List the clients currently watching the video stream |

## Command permissions

By default anyone in the bot's channel can type any command. The **Permissions** tab on the Music Bots page restricts that per command, by TeamSpeak server group.

- **Assign one or more server groups** to a command and only members of those groups may run it; everyone else gets a short refusal naming the group they'd need.
- **Admin bypass** — designate one or more server groups that skip *every* restriction, so you don't have to add your admin group to each command individually.
- Aliases that share a handler share one entry, so you can't restrict one and leave its twin open: `!skip`/`!next`, `!vol`/`!volume`, `!np`/`!nowplaying`, `!queue`/`!add`.

The default isn't the same for every command, deliberately:

- **Open to everyone until you say otherwise:** `!play`, `!stream`, `!np`/`!nowplaying` and `!voteskip` — the commands a fresh install expects everyone to use.
- **Closed until you grant a group:** everything else (`!stop`, `!skip`, `!vol`, `!queue`, `!radio`, the stream controls…). A command in this state shows a **"No group assigned — unusable"** badge and, in chat, tells the caller nobody has been granted access yet. This is the point of the feature: privileged controls shouldn't sit open until an admin remembers to lock them down.

The caller's groups are only looked up (via WebQuery) when a command actually has a restriction, so if you use none of this, the bots pay no extra round-trip.

## On a connection without WebQuery

A music bot only needs the host and the voice port, so it also runs on a [connection added without an API key](Setup-Remote-or-Hosted#1-enable-webquery-on-the-teamspeak-server) — for instance on a rented server whose host gives out no query access. Two things on this page go through WebQuery and differ there:

- **Command permissions can't be assigned.** The bot can't look up a caller's server groups, so the Permissions tab only explains that. The commands that are open to everyone by default (`!play`, `!stream`, `!np`) keep working for everybody; every other command stays refused, whatever else is configured.
- **The description template isn't shown.** Setting a client's description is something only a query connection can do (TeamSpeak 6 refuses it from the bot's own connection), so the template field carries a note and nothing is sent.

Playing music and the chat commands that are open to everyone work as usual. Adding the API key to the connection later gives the bot those two back without restarting it; removing the key takes them away again.

## When a bot can't connect

A bot's card on the **Bots** tab says what it is doing while it isn't connected (backend 2.53.0 and frontend 3.67.0 or later):

- **Connecting** — an attempt is running right now.
- **Retrying** — the last attempt failed. The card shows the retry number (of 10) and a countdown to the next attempt. The pauses grow with every failure, and the **Stop** button cancels the retries.
- **Failed** — no further automatic attempt. Either the bot gave up after the 10th retry, or the server refused it for good (a real ban, a wrong or missing server password, a full server, a permission the bot needs to connect, an identity whose security level is below what the server requires, the bot's unique ID already being connected - see [The bot's identity](#the-bots-identity) - or a nickname TeamSpeak does not accept). Press **Start** to try again once the cause is fixed; a manual start counts from one again.

**The nickname** needs 3 to 30 characters; spaces around it do not count, and TeamSpeak leaves out some decorated letters (for example 𝕄𝕦𝕤𝕚𝕜). A new nickname shows from the next track or the next connection on. From backend 4.19.1 a name of the wrong length is refused when you save it.

**Start** right after **Stop** first lets the old connection end, which takes half a second at most. While an attempt is already connecting, another **Start** is refused and says so (backend 4.19.1 and later).

Each state shows the reason below the headline in the server's own words — a ban's reason and the time left, the flood protection, an unresolvable host, a timeout — with a plain sentence for each kind of refusal. A **Start** that fails shows the same reason in its notification instead of a generic error. The list refreshes by itself every few seconds while a bot is connecting or waiting. Causes and fixes: [Troubleshooting](Troubleshooting#a-music-bot-wont-connect-or-play).

## The bot's unique ID

The **Edit** dialog of a bot (**Bots** tab, pencil on its card) has a read-only **Unique ID (UID)** field with a copy button (backend 2.56.0 and frontend 3.70.0 or later). It shows the ID the TeamSpeak server lists for that bot as its unique ID, so you can recognise the bot on the server side, for example with the search by unique ID on the **Client Database** page.

- It belongs to the bot's identity (see below), so it is there while the bot is stopped as well, and it stays the same until you replace the identity.
- The dialog for a **new** bot has no such field, because the ID only exists once the bot has been created: open **Edit** afterwards.
- The server only has an entry for the bot after its first connection, so anything that needs that entry (a server group, for instance) comes after the first start - see below.
- An empty field with a notice means the bot has no stored identity and connects with a new random one each time, so there is no fixed ID to show. Bots are created with an identity, so this should only affect a damaged or very old record.

## The bot's identity

Every bot connects with a TeamSpeak identity of its own: a key pair from which the server derives its unique ID. By default the app creates a new one when the bot is created. A bot can also use an identity you already have, for example one that already holds server groups (backend 2.170.0 and frontend 3.199.0 or later).

- **Importing.** The dialog for a new bot has an optional **Identity** field, and the **Edit** dialog has **Replace identity**. Both take the identity export of a TeamSpeak client (the `.ini` file, loaded with **Choose file** or pasted) or just its identity value (a number, `V`, then the key). The TeamSpeak 6 client cannot export identities yet; export it from the TeamSpeak 3 client, whose identities TeamSpeak 6 uses as they are. Something the app cannot read is refused with a notice and nothing is saved.
- **Replacing** asks for confirmation first, because the bot then has the new identity's unique ID. Server groups and permissions belong to the old unique ID and are not carried over; assign them to the new one yourself. A running bot keeps its connection and uses the new identity from its next start.
- **The private key** is stored encrypted. The interface shows only the unique ID and the security level; the key is never shown, exported or written to the change log.
- **One identity per bot.** The same identity should not be used by a TeamSpeak client and a bot at the same time: a server that allows only one connection per unique ID refuses the second one, and the bot's card then says so (**Failed**, no automatic retry).

### Security level

A TeamSpeak server can require a minimum identity security level (the virtual server setting for the needed security level). A bot below it is refused, and its card shows the level the server needs. The **Edit** dialog shows the bot's current **Security level** and can raise it:

- Choose a target level (at most 36) and press **Start**. Only you start it; the app never raises a level by itself. The unique ID stays the same.
- It runs in the background, also while the dialog is closed, and shows the level reached so far and how long it has been running. Each level costs about twice as long as the one before: on one CPU core roughly 50 minutes for level 30, 3.5 hours for 32 and two days for 36. Pick the level the server needs, not more.
- **Cancel** stops it and keeps the best level reached so far, which is saved as soon as it is found.
- One raise runs at a time for the whole manager; another bot's raise waits until it is finished or cancelled. A restart of the backend ends a running raise, keeping the level reached.
- The new level counts from the bot's next start.

## Duplicating a bot

**Duplicate** on a bot's card (next to **Edit**) makes an independent copy of it, on the same connection or another one and on the same or another voice port (backend 2.171.0 and frontend 3.200.0 or later). The dialog asks for a name ("… (Copy)" to start with), the connection and the voice port.

- **Copied:** all settings (nickname, volume, description, autoplay, idle pause, vote skip, fair queue, loudness, reported operating system) and the avatar.
- **Not copied:** the identity - the copy gets a new one, so it has its own unique ID and none of the original's server groups ([see above](#the-bots-identity)); its playlists; and **Start on boot**, which is off until you switch it on.
- **Default channel** only on the same virtual server. Elsewhere it stays empty and the copy joins the server's default channel until you set one.
- **Server and channel password** only on the same connection; on another one, enter them on the copy if the target needs them. The dialog says when either of these is left out.
- **Radio autoplay on another connection:** a radio station belongs to one connection's selection, so the copy uses the target's station with the same stream URL and adds it there if it is missing (backend 2.172.0 or later; before, such a copy played nothing).
- **Who may:** anyone who manages music bots, onto virtual servers they have access to. The usual bot limit (Settings) counts the copy too.

Making the new identity takes a few seconds, sometimes up to half a minute; the dialog says so while it works. The original bot is not changed.

## Bot templates

A template is a music bot saved once for the whole manager, independent of its connection (backend 2.176.0 and frontend 3.205.0 or later). Use it for a bot you want to set up the same way on several servers, also after the original bot is gone.

- **Saving:** the bookmark button **Save as template** on a bot's card asks for a name and a description. Anyone who manages music bots can save a bot they have access to. Saving again can replace one of your own templates instead of adding a new one; its version goes up (1.0.0, 1.1.0, ...).
- **Stored:** the settings (nickname, volume, description, autoplay, idle pause, vote skip, fair queue, loudness, reported operating system), the avatar and the autoplay radio station.
- **Never stored:** the identity, the server and channel passwords, the default channel and the playlists.
- **Deploying:** **Templates** at the top of the bot list shows every template with its creator and date. **Deploy** asks for a name and the voice port, with **All servers** in the [server selector](#which-bots-you-see) also for the connection, and creates a new, independent bot like a [duplicate onto another server](#duplicating-a-bot): a new identity, the server's default channel, **Start on boot** off. Enter passwords on the new bot if the server needs them. The radio station is matched by its stream URL on the target connection and added there if it is missing; an autoplay song is kept only if it still exists.
- **Who may:** anyone who manages music bots sees the list and deploys onto virtual servers they have access to. Only the creator of a template or an admin replaces or deletes it. A template stays when its bot or server is removed, and deleting a template leaves the bots made from it alone.

Templates for bot flows live in the [flow template library](Bot-Flows#the-template-library).

## Radio stations

The **Radio** tab has two levels (backend 2.172.0 and frontend 3.201.0 or later):

- **Station library** (button **Station library**): the built-in stations plus your own, the same for every server connection, including connections added later.
- **The server's selection**: the stations shown in the tab for the chosen server. Only these can be played on that server, by their number with `!radio <id>`, as a bot's autoplay or from a bot flow. Each server has its own selection, so one library of 30 stations can give one server 15 and another 8.

How it works:

- **Add** in the library puts a station on the chosen server. A station already there shows **Added**.
- **New station** in the library adds an own station for every connection. **Add Station** in the tab adds one directly to the server, and it joins the library too (each stream URL only once).
- **Own stations** can be edited and deleted in the library. Servers that already added one keep their copy, unchanged, so their numbers, autoplay and flows keep working.
- **Built-in stations** can't be deleted, only hidden, for everyone on this manager. **Hidden built-in stations** at the bottom of the library shows them again.
- **Who may:** anyone who manages music bots. The library is shared by the whole manager, independent of which servers someone has access to.
- **When updating** to this version, the own stations already added on your servers are copied into the library once, one per stream URL. The stations on the servers stay as they are.
- **Reset Radio Station IDs** under Settings still empties every server's selection; the library stays.

Stream URLs must be `http` or `https` and point to a public address.

## Pausing when nobody is there

A radio bot that plays to an empty channel all day still uses bandwidth and CPU. The **Create/Edit** dialog has a switch **Pause when alone**, below Autoplay, off by default (backend 2.60.0 and frontend 3.74.0 or later). Switched on, a field **Pause after (minutes)** appears, starting at 5. Before frontend 3.86.2 there was only the minutes field, where 0 meant off.

- **What it does.** Switched on, the bot pauses once it has been playing and no person has been in its channel for that long, and carries on with the same thing as soon as somebody comes in: a **radio station is tuned in again** (a live stream has no position to keep, so it simply carries on live), a **track continues where it stopped**.
- **Who counts as company.** Every voice client in the bot's channel except the bot itself and your other bots on the same server. ServerQuery clients (a query login, this app's own connection) don't count. To the bot, bots of other software and people who are muted or away are ordinary clients, so they do count.
- **Only its own pause is undone.** A pause you made yourself (the Pause button, `!pause`) stays until you resume it. Starting something else or pressing Stop ends the rule's claim on a pause, and switching the rule off continues a pause it had made. A stop of more than half a minute starts the time over, so pressing Play in an empty channel isn't paused again within seconds.
- **Autoplay is unchanged.** A bot with a radio station as its autoplay starts it even into an empty channel and pauses after the time you set.
- **Where it gets the information.** The bot learns who is in the channel from its own connection to the server, so this also works on a [connection without WebQuery](#on-a-connection-without-webquery), and a bot that is moved to another channel (by a bot flow, for instance) follows the new channel's occupants.

Pause and Resume also work on a radio station now: Pause stops the stream and Resume tunes it in again. Before, a paused station kept buffering in the background and Resume ended it.

Checked against a TeamSpeak 6.0.0-beta13.1 test server with a real station: the bot paused a minute after the last person left and carried on the moment somebody entered.

## Voting to skip a track

`!skip` is closed by default, so ordinary listeners can't move the bot on — and handing it out lets a single person skip whatever everyone else is listening to. `!voteskip` sits in between (backend 2.131.0 or later): the people in the bot's channel vote, and the track is skipped once enough of them agree.

- **How many votes.** More than a set share of the people in the channel, and at least a set minimum. The defaults are *more than 50 %* and *at least 1*: with 2 people both have to vote, with 3 or 4 it takes 2 or 3, and somebody alone in the channel skips with their own vote. Both values are set per bot; a higher minimum stops a single listener from ever skipping alone.
- **Who counts.** The same people as for [pausing when nobody is there](#pausing-when-nobody-is-there): every voice client in the bot's channel except the bot itself and your other bots; ServerQuery clients don't count. Somebody outside the channel can't vote.
- **One vote per person and track.** Typing it again only repeats the current count. A vote lapses when its owner leaves the channel, and fewer people in the channel can be enough to reach the threshold with the votes already there. Every new track — however it started — begins with no votes.
- **What you see.** The count (for example *Skip: 1/2 votes*) and the result go to the channel chat, so everybody knows how many votes are still missing. Refusals (vote skip switched off, not in the channel, already voted) only go to the person who typed it. `!voteskip` works from the channel chat and from a private message to the bot. While a vote runs, the bot's card on the **Bots** tab shows the count as well (for example *Skip votes 1/2*); voting itself only happens in TeamSpeak.
- **Stopping a vote.** `!veto` ends the running vote on the current track and refuses new votes for it, so the track plays to the end; the next track starts with a clean slate. The channel is told, and the bot's card shows *Skip vetoed*. Like `!skip`, it is closed by default: members of your admin bypass groups can use it, and you can open it to more groups in the **Permissions** tab.
- **A reminder in the channel.** Below the two values, a second switch **Hint in the channel on every new track** (off by default) makes the bot write one short line when a track starts, so listeners learn that they can vote. It has no effect while vote skip itself is off.
- **What a passed vote does.** Exactly what `!skip` does: the next track in the queue starts, and on the last one playback stops.
- **Only for tracks.** Radio stations and live streams can't be voted away (backend 2.133.1 or later): while one plays, `!voteskip` and `!veto` only answer that voting isn't available, and the channel reminder isn't posted for them. The video stream has no vote either. To end a station or live stream, use `!skip` or the web interface.
- **On or off.** New bots have it switched on; bots that existed before the update keep it off, so nothing changes for them until you switch it on. The **Create/Edit** dialog has a switch **Vote skip (!voteskip)** below *Pause when alone* (frontend 3.154.0 or later); switched on, it shows the two values as **More than (% of people)** (0–100) and **At least (votes)** (1–100). Like every chat command, `!voteskip` can be limited to server groups under [Command permissions](#command-permissions); it's open to everyone by default.

## Fair queue

Normally the queue plays in the order tracks were added, so someone who queues ten songs makes everybody else wait behind all ten. With **Fair queue** switched on (backend 2.161.0 / frontend 3.186.0 or later), requests from several people take turns instead.

- **Switching it on.** The **Create/Edit** dialog of a bot has a switch **Fair queue**, just above *Vote skip*. It is off for every bot, new or existing, until you switch it on. The change applies to the running queue right away: switched on, the tracks already waiting are dealt out fairly; switched off, they go back to the order they were added in.
- **How the order works.** Every person gets one track per round. The track that is playing counts as that person's turn, so someone who asks for a song while their own song plays waits for the others first. A newcomer plays right after the current round, not at the end of the queue. Example: Anna queued three songs, then Ben two and Cem one — the order becomes Anna, Ben, Cem, Anna, Ben, Anna.
- **Who counts as a person.** In TeamSpeak, whoever typed `!play` or `!queue`/`!add` (recognised by their unique ID, shown by nickname). In the web interface, the signed-in user — a whole playlist loaded there counts as that user's tracks, one per round. Tracks the bot adds by itself (a bot flow, autoplay) share one turn as if they came from one person.
- **What still jumps the line.** **Play now** in the web interface and `!queue play <n>` start a track immediately, fair queue or not. Moving tracks up and down by hand works as before, and a moved track stays where you put it.
- **Shuffle.** With fair queue on, shuffle only mixes the order of each person's own tracks; the rounds stay fair.
- **Where you see it.** The **Queue** tab shows *requested by …* under each track and a **Fair order** badge while the mode is on. `!queue` lists the name behind each track and says *fair order* in its first line.

> Radio stations and live streams are not affected: a station or live stream holds the queue until it is skipped or stopped, as described under [Live streams](#live-streams).

## Even out loudness

Songs are mastered at very different loudness: a quiet old recording and a modern loud track can be 15–20 dB apart, so people keep reaching for the volume. With **Even out loudness** switched on (backend 2.164.0 / frontend 3.191.0 or later), a bot plays songs, YouTube tracks and radio stations at about the same loudness.

- **Switching it on.** The **Create/Edit** dialog of a bot has a switch **Even out loudness**, below *Fair queue*. It is off for every bot, new or existing, until you switch it on. Switched on, it shows **Target loudness (LUFS)**: −16 by default, a whole number from −30 to −6 (closer to 0 is louder). The change applies from the next track.
- **How it works.** Each song is measured once (EBU R128) and the result is stored. When it plays, the bot raises or lowers it by a fixed amount to reach the target; a limiter only catches peaks that would clip. The level inside a song is not touched, so quiet passages stay quiet and nothing pumps.
- **Songs and YouTube.** A song that has not been measured yet is measured right before its first play, which delays that start by roughly 0.3 s per minute of audio (about 3 s for a 10-minute mix). After that it starts as fast as before.
- **Radio stations.** A station is measured during its first minute in the background and plays unchanged meanwhile; from the next start on it is evened out.
- **The existing library.** While at least one bot has the switch on, the backend measures the media library and the radio stations one by one in the background. The dialog shows the progress while it runs.
- **What stays the same.** Live streams (Twitch, Kick, YouTube live) are never changed. The volume slider and `!volume` work as before, on top of the evened-out level. With the switch off, playback is exactly as it was.

## Music schedule

A music bot can switch between playlists and radio stations at set times of day (backend 2.162.0 / frontend 3.187.0 or later), for example a morning playlist, a station in the evening. It is a bot flow, not a setting of the bot: **Bot Flows → From template → Music Schedule** asks for the music bot's ID, a time zone and one line per switch, `HH:MM playlist <id>` or `HH:MM radio <id>` (at most 12 lines, every day; lines it can't read are skipped). Like every template, the flow starts switched off. Any other schedule, weekdays for instance, can be set in the cron triggers afterwards.

- **What a switch does.** The tracks of the previous switch leave the queue; requests people made stay. A song that is playing plays to its end; a station that is playing stops right away.
- **To a playlist.** Its tracks join the queue behind the requests. With [fair queue](#fair-queue) on, they take the bot's turn between the requests.
- **To a station.** The station starts once the queued requests have played. Nothing refills the queue after that: the station keeps playing until the next switch, a skip or a stop.
- **The bot must be connected.** A switch on a bot that is not connected fails and shows up in the flow's execution log. A paused bot stays paused.
- The flow node behind it is **Voice Play** with the mode *Switch (music schedule)*, see [Bot Flows → Actions](Bot-Flows#actions).

## Live streams

A music bot can play the **sound** of a channel that is live right now: a Twitch or Kick channel, a YouTube live, or anything else yt-dlp reports as live. Use `!play <link>` / `!queue <link>` in the channel chat or play the link from the web interface, the same way as a song.

* **It plays until it is stopped or skipped.** A live entry has no length, so it holds the queue: what comes after it starts once someone skips or stops it, or the channel ends its broadcast.
* **Short dropouts are bridged.** If the connection breaks, the bot looks the stream up again, up to three times in a row. If the stream delivers too little sound for a while, the bot pauses until a few seconds are buffered instead of stuttering.
* **When the channel goes offline,** the bot stops, says so in its channel and goes on with the queue. Asking for a channel that is not live is answered with *The channel is not live right now*.
* **Switch and time limit.** Under **Settings → Streaming** an admin can switch live streams off (on by default) and set a limit in minutes after which a live stream ends (0 = no limit), [separately for each server connection](#stream-settings-per-server-connection). [Pausing when nobody is there](#pausing-when-nobody-is-there) applies to live streams as well.
* **Signed-in content** (subscriber-only, age-restricted) uses the same cookie file as YouTube, see [Age-restricted and members-only content](#age-restricted-and-members-only-content).
* **Not for the library.** A live link cannot be downloaded into the media library; that request is refused with a message.
* **As a video stream** (`!stream` or the Video tab) a live channel plays with picture and sound, see [Video streaming](#video-streaming). That is a separate switch, off by default.
* **Title and preview picture.** The bot shows the stream's own title (what the broadcaster set, not just the channel name) with the channel as the artist, and looks both up again every few minutes, so its nickname, its description and the web interface follow a renamed stream. The bot card and the Video tab show the stream's preview picture; the manager's backend loads it, so the platform does not see who views the manager.
* **In the web interface** a live entry carries a red **LIVE** badge instead of a length (bot card, Queue tab, Video tab, request history). Whoever has the bot open gets a short notice when a live stream ends and why (channel offline, time limit, no longer reachable). If live streams are switched off, the web interface says so and offers admins a way to the setting.

A live stream is continuous load: it keeps one ffmpeg process and the stream's bandwidth busy for as long as it runs. Only stream content you are allowed to pass on.

## Permissions a bot needs

A music bot is an ordinary TeamSpeak client: what it may do comes from its server groups, the channel it sits in and the groups of the people it talks to. A brand-new bot is only in the server's default group (usually *Guest*) until you add it to another group after its first connection, as described under [Flood protection](#flood-protection-on-the-teamspeak-server).

What a bot runs into most often:

| What the bot does | Permission it needs | Typical refusal |
|---|---|---|
| Joins its **default channel** | `i_channel_join_power` at least the channel's `i_channel_needed_join_power` (plus the channel password, if any) | A channel with a high needed join power |
| Answers a chat command **privately** (`!np`, `!queue`, error messages) | `i_client_private_textmessage_power` at least the caller's `i_client_needed_private_textmessage_power` | Admins in a group with a high needed value (a copy of a query admin group often has 100) |
| Posts in its **channel** (vote-skip status, hints) | `b_client_channel_textmessage_send` | A group without channel chat rights |

From backend 2.168.1 and frontend 3.196.2 a refused action does not end the bot's connection. The bot stays connected, and its card on the **Bots** tab names what was refused and which permission is missing. For example, it might say that the default channel could not be joined because of `i_channel_join_power`, and the bot then waits in the server's default channel. The bot does not fall back to answering in the channel when a private reply is refused. The backend log has a line for each refusal. The note goes away with the bot's next start.

To fix it, raise the bot's power in its group, or lower the needed value on the channel or on the caller's group. Then restart the bot. [Permissions](Permissions) shows which group grants a value. Before that version, every such refusal disconnected the bot with "The server password is wrong" (error 2568) — see [Troubleshooting](Troubleshooting#a-music-bot-wont-connect-or-play).

## Flood protection on the TeamSpeak server

The server's anti-flood protection treats a bot like any other client. A bot that sends many commands in a short time is throttled: the server refuses most of them with `client is flooding` (error 524) instead of carrying them out. Keep that off your bots:

1. Create a server group for them (for example "Bots") and give it the permission `b_client_ignore_antiflood` (*Ignore Antiflood*) — see [Server and Channel Groups](Server-and-Channel-Groups).
2. Add each bot to that group **after its first connection**. The server only knows a bot's identity from then on, so this is a step after creating and starting the bot, not before — bots are normally set up one after another, and each one needs it once.

In a test on a TeamSpeak 6 server with the default limits, a bot that sent 400 commands in a burst had 391 of them refused without the permission and none with it.

This covers a bot's **commands** only. A bot in that group was refused just like any other when the server's per-IP limit on new connections was exceeded — if you see "banned (flood prevention …)" when a bot connects, see [Troubleshooting](Troubleshooting#a-music-bot-wont-connect-or-play).

## The media library

Audio and video live in a shared folder on the backend (`MUSIC_DIR`, see [Configuration](Configuration)). You can get files in there three ways:

* **Upload** through the Library tab — the title comes from the file name, and a name like `Artist - Title.mp3` fills in the artist as well. Names in any script work (umlauts, Cyrillic, Chinese, emoji; backend 2.134.1 or later); a song uploaded with an older backend that shows a garbled title is fixed by uploading it again.
* **Download by URL** through the Library tab — kept permanently
* **Scan for new files**, which picks up anything already sitting in the folder, for instance a volume shared with another application

New uploads and downloads are sorted into `music/` and `video/` subfolders automatically; anything sitting loose in the root is still found.

> Neither chat command can interrupt a running track - that is deliberate, so nobody in the channel can cut off what everyone else is listening to. Interrupting on purpose is done from the web interface, where the Play Music dialog offers **Play** and **Queue** next to each other for both library tracks and previously requested links.

> **"Keep played songs"** (Settings → YouTube) controls only the ad-hoc downloads made by `!play`, `!queue` and `!stream`. Turn it off and those are deleted about an hour after playing, to save disk space. Anything you added deliberately through the Library tab is always kept.

## Video streaming

Sources can be YouTube, Twitch, Kick, a direct URL, or a video already in your library. A channel that is live right now can be streamed too, once an admin switches on **Settings → Streaming → Play live streams as video** for the bot's [server connection](#stream-settings-per-server-connection) (off by default; the [time limit for live streams](#live-streams) applies here as well). It is streamed straight from the source, not downloaded, and runs until it is stopped or skipped or the channel goes offline; then the bot says so in its channel and goes on with the stream queue. If the picture breaks off or stands still for about 20 seconds, the stream is looked up again (up to three times) while viewers stay connected. During a **Twitch ad break** viewers see a notice saying so instead of the ad, and the stream picks up again right after it. YouTube, Twitch and Kick sources are downloaded once before playback starts rather than streamed live from the CDN — that avoids a rate-limited source and gives noticeably better quality, at the cost of a short wait before the stream begins.

### Several streams at the same time

Each music bot can stream its own video, with its own picture, queue, viewers and preview. Stopping or skipping one leaves the others alone (backend 4.15.0, frontend 4.21.0 and sidecar 4.1.0 or later).

**As shipped, one stream runs at a time.** An admin can allow more under **Settings → Streaming**, where two limits work together:

- **Limit for the whole manager**: how many streams may run at once across all servers, from 1 (the default) up to 20.
- **Video streams at a time on this connection**: how many of them the bots of one server connection may use. 0 (the default) means no limit of its own, so only the limit for the whole manager counts.

A start above a limit is refused, in the web interface and with `!stream`. The message says which limit is reached and which bots are streaming; bots you have no access to are only counted. Lowering a limit does not end streams that are already running.

**What a stream costs.** Every stream is encoded separately, and every viewer gets a copy of their own. Rough values from a test on a desktop processor:

| Preset | CPU per stream | Upload per viewer |
|---|---|---|
| 480p | about a third of a core | about 2 Mbit/s |
| 720p | about one core | about 4.5 Mbit/s |
| 1080p | a little over one and a half cores | about 7 Mbit/s |

Raise the limit step by step and watch the processor load while the streams run. If it gets tight, pictures start to stutter for the viewers of all streams.

**Viewers share one range of UDP ports.** A viewer takes several ports of it, so the shipped range is enough for about 20 viewers over all streams together. When it is used up, the next viewer is turned away with a private message that says so. How to make the range larger: [Configuration](Configuration#sidecar-video-streaming).

### Video length limit

YouTube, Twitch and Kick videos are limited to **15 minutes by default**. An admin can raise that under **Settings → Streaming → Longest video for a stream (minutes)**, from 1 up to 240 minutes (backend 2.99.0 and frontend 3.116.0 or later; before that the 15 minutes were fixed). A longer video is refused with a message that names the limit and where to raise it. Because the whole video is downloaded before it plays, a long one takes correspondingly longer to start; the time the download may take grows with the limit. Library files and direct URLs are not affected by the limit.

### The stream queue

`!stream` behaves like `!play`: if nothing is streaming it starts one, and if something already is, the new video is **lined up behind it** rather than cutting off whatever everyone is currently watching. The reply tells you the position. When a video plays through, the next one takes over without the stream going down — viewers stay connected and keep watching. Only an empty queue stops the stream.

`!streamqueue` prints what is playing and what follows; `!streamskip` moves on early. Removing a single entry, and switching over immediately instead of queueing, are done in the web interface: the source field there offers both **Queue** and **Switch now**, and the **Up Next** panel lists the queue with a remove button per entry and a skip button.

A queued link is only fetched when its turn comes, so queueing ten videos does not download ten files up front. The flip side is that a link can have gone stale by then — deleted, region-locked, or longer than the [length limit](#video-length-limit). Such an entry is skipped with a log line and the queue carries on; it does not end the stream.

> Queueing is per stream, not per bot. `!stopstream` is an explicit "that's enough" and discards anything still queued.

### Quality

Presets are 480p (1500k, 30fps), 720p (4000k, 60fps) and 1080p (6000k, 60fps). A preset sets resolution, frame rate and bitrate together.

What a bare `!stream <url>` uses is configurable under **Settings → Streaming** — resolution, frame rate, bitrate and volume, with one button to put the shipped values back. The **Video** and **Library** tabs start from the same values, for everyone who may manage the bot's connection. The same tab sets when a stream nobody watches ends, see [below](#ending-a-stream-nobody-is-watching), and the [longest video](#video-length-limit) a stream accepts. Naming a preset in chat still wins for that one stream. Raise or lower these to match what your server can actually push: both upload bandwidth and CPU are shared by every bot on the machine, and viewers reporting stutter is the signal to come down a step.

### Stream settings per server connection

Every server connection has its own values under **Settings → Streaming** (backend 4.14.0 and frontend 4.19.0 or later): quality, volume, the longest video, when an unwatched stream ends, the switches and time limit for live streams, and [how many of its bots may stream at the same time](#several-streams-at-the-same-time). A bot always uses the values of the connection it belongs to.

- **Which connection you see.** The page follows the server selector at the top and names the connection it shows. The values belong to the connection, so they apply to all its virtual servers.
- **All servers.** With **All servers** in the selector you set several connections at once. A field whose value is not the same everywhere says **differs**. Saving first asks, naming the connections, and then writes only the fields you changed; everything else stays as it is on each connection.
- **After the update.** Every connection that already existed took over the values that applied to the whole instance before. A connection you add later starts with the shipped values.
- **Who may do what.** Only admins change the values. Whoever may manage the music bots of a connection can stream with them.

Bandwidth and CPU are still shared by all bots on the machine, whatever connection they belong to. The YouTube settings (cookies) apply to the whole instance as before.

### Ending a stream nobody is watching

**Settings → Streaming** has a field **End the stream when nobody is watching (minutes)** (backend 2.58.0 and frontend 3.72.0 or later). A stream with no viewer for that long is ended by the bot, so a forgotten stream doesn't keep using upload bandwidth and CPU. **0**, the default, means never; the field takes whole minutes up to 1440.

- **When the clock runs.** It starts when the last viewer leaves, or when the stream starts if nobody ever joined, and a viewer joining resets it.
- **Who counts.** The viewers listed in the web interface. The preview player there does not count. While someone is in the list the clock doesn't run. A client that was shut down hard (killed in the task manager, say) leaves the list by itself after about 20 to 30 seconds, as seen on a real server, and the clock starts then; an entry that stays longer can be removed with its remove button.
- **What happens at the end.** The bot ends the stream exactly as `!stopstream` does, which also discards anything still queued.
- **Changing the value** applies to a stream that is already running and has been empty for a while as well: a value below the time already waited ends it at once, and 0 lets it run on.

Checked against a TeamSpeak 6.0.0-beta13.1 test server with a real bot and sidecar: with 1 minute set and nobody watching, the stream ended 60 seconds after it started, and a viewer joining kept it running past that point.

### Volume

Streams start at **10% of the video's own level**, and that is almost certainly what you want. A video is mastered at whatever loudness its creator chose, which is routinely far above the level people speak at in a channel — a stream at its own level arrives as a shout. Viewers can turn their own player up; they cannot turn down something that is already too loud for them.

The percentage is set under **Settings → Streaming** for each [server connection](#stream-settings-per-server-connection) and applies from the next stream on. There is no control on a running stream on purpose: ffmpeg fixes the level when it starts, so changing it mid-stream would mean restarting the video for everyone watching. Decide before you start, or restart the stream.

The level in force is shown in the stream's status line in the web interface, next to the preset — worth a look if someone reports that a stream is inaudible.

The web interface has a preview player with a mute toggle, and a live viewer list where you can remove individual viewers.

Video needs the sidecar container running, and its UDP ports reachable — see [Deployment](Deployment), which covers the single most common reason streaming fails.

## The bot's appearance

From the Create/Edit dialog you can set a custom avatar and a description template that updates live.

Description placeholders:

| Placeholder | Meaning |
|---|---|
| `{title}` | Title of the current track |
| `{artist}` | Artist, if known |
| `{remaining}` | Time left in the **current track**, formatted (`"42 min"`, `"1h 5min"`); empty for live streams |
| `{remaining_min}` | Time left across the **whole queue** — this track plus everything after it — as plain minutes; empty while the current track's length is unknown |
| `{elapsed}` | Time played so far |
| `{duration}` | Total track length; empty for live streams |
| `{queue_length}` | Number of tracks still queued after this one |

The description refreshes whenever something actually changes, plus roughly every 30 seconds while playing — but only if your template contains a time placeholder, so it isn't polled needlessly otherwise. When nothing is playing it shows an idle form rather than going blank.

> ⚠️ **The avatar is currently broken by a TeamSpeak 6 server bug**, not by this app: it displays correctly to TS6 clients but hangs on "Loading Image" in TS3. This was isolated to the server software and [reported upstream](https://github.com/teamspeak/teamspeak6-server/issues/122). The description template is unaffected.

## Request history

**Music Request History** (*System* in the navigation, admins only) lists the songs people have asked the bots for, newest first: the title, how long ago it was requested, and a link that opens the source (the YouTube page, say) in a new tab.

* **Play it again:** pick one of the server's connected bots in the selector at the top, then use **Play** (interrupts what is running) or **Queue** (lines it up behind it, or starts it if the bot is idle) on an entry. With no bot of the server connected, the buttons stay disabled.
* **The same list in the play dialog:** a bot's **Play…** dialog has a **History** tab with these entries and the same two buttons, for that bot.
* **Loading takes a moment:** a song that is not downloaded yet is fetched first, which can take several seconds. The clicked button shows a spinner until the song starts.
* **What is recorded:** a song that is fetched from a link or a search — through `!play` and `!queue` in the chat, or the same actions in the web interface. Radio stations, tracks that are already in the library and video streams (`!stream`) are not.
* **Live channels** are marked **LIVE** (from frontend 3.130.0 on; older entries have no badge). Playing one again starts the channel anew, so it only works while the channel is live.
* **One row per link.** Asking for the same song again does not add a second row; it moves the existing one to the top with the new time.
* **Per server connection, newest 25.** The list belongs to the selected connection (all its virtual servers and bots together). Only the latest 25 entries are kept; older ones are deleted when a new song is requested. It records the song, not who asked.
* There is nothing to delete or clear by hand, and it does not need WebQuery, so it is also there on a connection added [without an API key](#on-a-connection-without-webquery).

## Age-restricted and members-only content

yt-dlp needs cookies for those. Manage them under **Settings → YouTube** — upload a `cookies.txt` or paste its contents. They are validated against YouTube on upload, every six hours, and on demand, because cookies rotate and quietly go stale; a banner appears when YouTube rejects them. If the check itself could not run, the page says so with the reason instead.

The same cookies help when YouTube takes the server for a bot and asks for a sign-in, which can happen with any video, not only restricted ones. The error message says which of the two it is.

***
v0.42, last edited 25.12.2026
