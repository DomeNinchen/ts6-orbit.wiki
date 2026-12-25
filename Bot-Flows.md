# Bot Flows

A bot flow automates something on your server: a **trigger** fires, and a chain of **actions** runs, with **conditions**, **variables** and **loops** in between if you need them. You build them in a visual editor — drag nodes onto the canvas, connect an output dot to an input dot — and nothing runs until you enable the flow.

> Three things trip everyone up at least once, so they're worth stating first: a new flow is **disabled** until you switch it on; **event triggers need SSH** configured on the connection (everything else works with WebQuery alone); and a stored WebQuery result is **always a list**, even for a single-row command — see [Placeholders](#placeholders-and-expressions) and [Tips and Pitfalls](Tips-and-Pitfalls).

## The shape of a flow

Every flow starts with exactly one trigger and flows left to right through whatever you connect after it. Most nodes have a single output; conditions have two (true / false); actions can optionally expose an **error output** so the flow carries on down a different path when the action fails instead of stopping. A [subflow](#subflows) is the exception: it has no trigger and starts at its Subflow Start node.

## Which server's flows you see

The **Bot Flows** page follows the server selector at the top: it lists the flows of the selected virtual server. The selector's first entry on this page, **All servers**, lists the flows of every server you may use instead; each card names its server.

- **Creating with All servers:** a new flow, a template and an import ask for the connection and the virtual server the flow belongs to, starting with the last single server you had selected.
- **Global variables and secrets** belong to one virtual server, so they only show while a single server is selected.
- **The choice is remembered.** Pages that need a single server keep using the last one you selected, and back on the Bot Flows page **All servers** is still on until you pick a server there.
- A flow whose virtual server was deleted belongs to none you could select. You find it under **All servers**.

## Triggers

| Trigger | Fires when | Needs |
|---|---|---|
| **Event** | A live TeamSpeak event happens — a client joins (`notifycliententerview`), leaves (`notifyclientleftview`), moves channel (`notifyclientmoved`), a chat message, and so on | **SSH** on the connection ([Getting Started](Getting-Started#why-ssh-is-optional-and-what-you-lose-without-it)) |
| **Cron** | A schedule you give in cron syntax comes round | — |
| **Webhook** | An external system calls this flow's webhook URL with its secret ([details](#calling-a-webhook)) | — |
| **Chat command** | Someone types a `!command` you define | SSH, same as events |
| **Support Case Taken** | A supporter takes a waiting client of a [support queue](Support-Queue), in TeamSpeak or on the page — for every queue of the virtual server or one you pick ([fields](#what-each-event-carries)) | — |
| **Recording Started/Stopped** | A client starts or stops TeamSpeak's built-in recording, on any channel of the virtual server ([details](#detecting-recordings)) | — |

Only event and command triggers need SSH, because those are the live server-side events WebQuery can't poll for. Cron, webhook, support-queue and recording flows work on a WebQuery-only connection.

### Calling a webhook

A webhook trigger has a path, an HTTP method (or "any") and a secret. The URL is the manager's address followed by `/api/bots/webhook/` and the path; the caller sends the secret in the **`X-Webhook-Secret` header**. The trigger's settings in the editor show an example call with the real URL, the secret left as a placeholder. A trigger without a secret never fires, and the webhook templates ask for one. Several flows may share one path; a call then starts every one of them whose secret matches. The secret is never part of the event data.

The older form with the secret in the address (`?secret=...`) still works while the admin setting **Allow ?secret= in the address** (Bot Flows page, **Webhooks** card) is on, which it is by default. Addresses end up in the access logs of every proxy on the way, headers usually don't, so each flow counts the calls that still use the address: the flow's card shows a badge with the number, and the webhook trigger in the editor a warning with the time of the last one. Switch those callers to the header; once no flow shows the badge any more, the setting can be turned off, and such calls then get 404. `{{event.webhook_query}}` holds only the other query parameters.

Before a call reaches any flow, the manager checks its size and how often the caller's address has called (the same **Webhooks** card, admin only): a body of at most **1 MB**, at most **120** calls with a matching secret and **10** failed calls (unknown path or wrong secret) per address and minute. Failed calls are counted apart and much more strictly, so somebody guessing secrets is stopped long before a real caller from another address notices, and the [Connection Journal](Connection-Journal) records the address once a minute while it is held back. Behind a reverse proxy the address is only right with the right `TRUST_PROXY` ([Deployment](Deployment#the-visitors-address-behind-a-reverse-proxy)). A proxy in front can have a smaller body limit of its own ([Deployment](Deployment#webhooks-behind-a-reverse-proxy)).

What the caller gets back:

| Answer | Meaning |
|---|---|
| **200** `{"triggered": n, "dropped": m}` | `n` flows started; `m` were already running their maximum number of executions and did not start this time |
| **429** `{"triggered": 0, "dropped": m}` with `Retry-After` | Every matching flow was busy; nothing ran. Try again after the given seconds |
| **404** `{"error": "Not found"}` | Unknown path, wrong method or wrong secret — deliberately the same answer for all three, so nobody can probe for valid paths |
| **413** `{"error": "Request body is too large"}` | The body is above the size limit; nothing ran |
| **429** `{"error": "Too many ..."}` with `Retry-After` | This address made too many calls (or too many failed ones) this minute; nothing ran |

A caller that must not lose an event should retry on 429: nothing ran. A 200 with `dropped` above 0 means only some of the flows on that path ran; retrying the same call would start the others again, so give a flow that must never miss a call a path of its own.

### Signed webhook calls

A caller that can compute an HMAC can sign its calls instead of sending the secret. A signed call is accepted only once and only shortly after it was made:

- **`X-Webhook-Timestamp`** — the current time in Unix seconds.
- **`X-Webhook-Signature`** — `sha256=` followed by the hex HMAC-SHA256 of the timestamp, a dot and the body exactly as sent (`<timestamp>.<body>`; for a call without a body, the timestamp and the dot), with the trigger's secret as the key.

The manager accepts a signed call when the timestamp is at most **5 minutes** off its own clock and the same signature has not been used on that trigger before. The secret itself never travels. A call with a signature is judged by the signature alone; a wrong or stale one gets the same 404 as a wrong secret, and the backend log names a stale timestamp or a repeated signature when the signature itself was right — the usual cause is a caller whose clock is off. Used signatures are remembered in memory, so right after a backend restart one repeat inside those 5 minutes would still get through.

Signed calls are accepted on every webhook trigger. The trigger's switch **Require a signature** (off by default) makes them the only way in: the bare secret in the header or the address no longer fires it. Switch the caller to signing first, then turn the switch on. With the switch on, the editor's example call shows how to sign with common command-line tools.

### How many runs at once

One flow runs at most **20 executions at the same time** by default; this matters mostly for flows that wait (a Delay node) and fire often. A trigger beyond that is not queued: it is dropped, whatever started it — event, chat command, schedule or webhook. Dropped triggers are not silent: the flow's card on the Bot Flows page shows a warning badge with how many were dropped in the last 24 hours, the flow's [execution list](#watching-a-flow-run) has an entry for them, the backend log names the flow and the trigger type, and a webhook says so in its answer (above). Executions still running when a flow is switched off or saved keep counting until they end (one that waits in a Delay ends as [cancelled](#when-the-backend-restarts) once its Delay is over, if the flow is still off), and executions that go on after a backend restart count again. The limit is an instance-wide admin setting on the **Executions: retention and limit** card at the bottom of the Bot Flows page (1 to 200); a change applies at once. Raise it only if the flow's actions can cope — every running execution may be talking to TeamSpeak at the same time.

### How long one run may take

A run ends as **failed** with the reason "Time limit" once it has run longer than a set time in total — by default **30 minutes**, counted from its start, also across a [backend restart](#when-the-backend-restarts). The check happens before every node and when a Delay ends: a run waiting in a Delay is not woken early, it ends when the Delay is over, and a WebQuery command or HTTP request already under way still finishes. The value is set on the same **Executions: retention and limit** card (0 to 1440 minutes, 0 = no limit) and applies to running executions too. Most flows finish in seconds; a flow built to wait on purpose, with many Delays in a row, needs a higher value. The [test mode](#testing-a-flow) is never limited.

### Detecting recordings

The **Recording Started/Stopped** trigger reacts to TeamSpeak's own record button: choose whether the flow starts when a client **starts** or **stops** recording. It watches every voice client in every channel of the virtual server, including channels created later; query clients never count. Two optional fields leave clients out: **Ignore server groups** and **Ignore channels**, each a comma-separated list of IDs — a client in one of those groups, or sitting in one of those channels, does not start the flow. The event carries the client's `clid`, so Kick, Move, Poke and Send Message act on that client directly ([fields](#what-each-event-carries)).

TeamSpeak sends no event when someone starts recording, so the manager reads the client list over WebQuery at a fixed interval — every **5 seconds** by default, set on the **Executions: retention and limit** card (**Recording check**, 2 to 60 seconds). It costs one request per virtual server and interval, and only while at least one switched-on flow on that virtual server uses the trigger. A recording is therefore noticed up to one interval late.

- A client who is already recording when the watch begins — the backend starts, or the flow is switched on or saved — counts as having started once.
- A client who leaves while recording does not start a "stops recording" flow; use the Client Disconnected event for that.
- Only TeamSpeak's built-in recording is detected. The client reports it itself, so recording with other software (a screen recorder, a capture tool) cannot be seen.

## Actions

The editor groups them; the full set:

- **Moderation** — Kick, Ban, Move, Message, Poke, Poke Group, AFK Mover, Idle Kicker. AFK Mover can be limited to clients who are **muted** (microphone, speakers or either); TeamSpeak resets a client's idle time when they mute, so "idle for N seconds" then means "muted for N seconds without doing anything else".
- **Channels** — Create, Edit, Delete, Temp-Channel Cleanup, and Animated Channel (a name that cycles on a timer, run as a background job; each Animated Channel node animates its own channel at its own speed, with a time zone for `{{time.*}}` in the text, and renames through the Bot Identity when one is set). TeamSpeak puts the connection that creates a channel into it; the flow's connection leaves again once a Move action puts someone in, or when the run ends, so a temporary channel is deleted as soon as its last user leaves. Until then, other runs on the same virtual server wait before creating a channel of their own. If the backend stops while the connection still sits in such a channel, the next start moves it out.
  **Channel Pool** keeps a number of free channels ready below a parent channel. Its channels are the direct sub-channels whose name fits a pattern with `{n}` for the number (`Talk {n}` → Talk 1, Talk 2 …); other channels below the parent are left alone. When fewer than *keep free* (1-10) are empty, it creates the lowest free number, sorted after the next lower one, until the pool has *at most* (1-50) channels; then it writes a warning instead. Empty ones beyond *keep free* are removed, highest numbers first (unless switched off), and a channel someone has just joined is never removed. Channels are semi-permanent (TeamSpeak removes them at a server restart and the pool creates them again) or permanent, optionally with a client limit. It waits for, and holds, the same lock as Create Channel, so two runs at once cannot create the same number, and the flow's connection leaves a new channel right away. The name with the highest number may be at most 40 characters.
- **Groups & ranks** — Add to / Remove from a server group, Rank Check (automatic ranking by connection time; the [Rank System](Rank-System) page counts active time instead and can take over a Rank Check flow's times), Give Rank Time (gives or takes away rank-system hours for one client - empty client field = the client of the event - within the rank system's daily bonus limit; see [Rank System → Bonus rules](Rank-System#bonus-rules)), Count Online in Groups (optionally also stores the sorted nicknames, one per line, and leaves out clients marked away, server groups you name or this manager's own music bots), Exclusive Groups, List Membership (maintain a named list, e.g. an ignore list).
  **Exclusive Groups** takes a list of server groups in priority order: a client in two or more of them keeps the first one listed and loses the others. It reads every group's members, offline ones included, or, with *only the triggering client*, just the client of a connect event. At most 100 removals per run (the rest follows on the next run, with a warning); every removal is a line in the execution log.
- **Server** — Set Server Name: changes only the virtual server's name, cut to TeamSpeak's 64 characters. An empty or unchanged name writes nothing, so a flow on *Server Edited* that sets the name does not trigger itself again.
- **Clean-up** — Inactive Channels and Inactive Clients, see [Deleting nodes](#deleting-nodes) below.
- **Integration** — WebQuery (run a raw ServerQuery command and store its result — only commands from a fixed list: ones that would stop, delete or reconfigure the server itself, or create or read privilege keys, are refused, and the flow's execution log says "not allowed in bot flows"), HTTP Request (call an external API), Webhook (send an outgoing webhook), Generate Code.
- **Support** — Queue for Support: moves the client of the event into the waiting channel of the [support queue](Support-Queue) you pick, which then queues them like anyone who walks in. It does nothing for a client who is already there, and skips with a warning in the execution log when the queue is off, the client is one of its supporters, or the queue takes nobody while no supporter is available.
- **Voice** — Play, Stop, Pause/Resume, Skip, Seek, Volume, Join Channel, Leave Channel, TTS — for driving a music bot from a flow. **Play** takes a song, a playlist or a radio station (of the bot's own server) and has a **Mode**: *Add to the queue* (the default; a station starts right away) or *Switch (music schedule)*, which takes the tracks of the previous switch out of the queue, keeps requests and lets a playing song finish, see [Music Bots → Music schedule](Music-Bots#music-schedule).

### Trying an action again

Actions that do one thing — Message, Poke, Kick, Ban, Move, Create/Edit/Delete Channel, Add to / Remove from group, WebQuery, Webhook and HTTP Request — have the setting **Retry on passing errors**: off (one attempt) or up to 5 attempts. Bulk, clean-up and voice actions do not have it.

- **Only errors that go away by themselves are retried:** no connection to the server or the address, a timeout, a busy or unreachable web server (HTTP 408, 429, 502, 503, 504) and TeamSpeak's answer that too many commands came at once. Errors that a second attempt would not change take the error output at once: missing rights, a client or channel that is not there, a [flood ban](Troubleshooting), any other HTTP status.
- **Waits double:** 2, 4, 8, 16 seconds between attempts; after TeamSpeak's flood answer at least 5 seconds.
- **The result:** success takes the normal output. When the last attempt fails too, the action takes its **error output** as without the setting, with the error in `{{temp.lastError}}`. `{{temp.attempts}}` holds how many attempts it took.
- **A timeout does not prove the request failed:** the server may have carried it out without its answer arriving. A message or webhook can then arrive twice; keep the setting off where that matters.
- **The wait does not survive a backend restart:** the run is [interrupted](#when-the-backend-restarts) and the action is not tried again. A flow switched off during the wait is cancelled. The wait counts towards the run's [time limit](#how-long-one-run-may-take).

## Flow control

- **Condition** — an expression; the flow takes the true or false output. See expressions below.
- **Switch** — several conditions in one node, checked from top to bottom: the flow continues on the output of the first one that is true (`case_1`, `case_2` …), or on `else` when none is. 2 to 10 cases, each an expression like a Condition's (one that cannot be evaluated counts as false). **Add case** adds one; only the last case can be removed, together with its connections, so the others keep theirs. Use it instead of a chain of Conditions when a value can be one of several things, for example a client's group or the word after a chat command.
- **Rate Limit** — lets at most a set number of runs through within a time window (up to 1000, windows up to 86 400 seconds), counted per *Count per*: a placeholder that tells apart whom the limit applies to, such as `{{event.invokeruid}}` for the sender of a chat message or `{{event.clid}}`; left empty, everyone shares one count. Runs within the limit take the **true** output, runs beyond it the **false** one. Only runs let through are counted, so someone who keeps trying while blocked gets through again once their earlier runs have left the window. The counts are kept in memory: a backend restart starts them afresh. A [test](#testing-a-flow) uses the current counts but adds nothing to them.
- **Debounce** — lets a burst of events through once. A run waits here for a quiet time (1 to 300 seconds). When another run with the same key arrives meanwhile, the waiting one ends at once — it shows as completed, with the note *Merged* in the execution list — and the new one waits afresh. Only the last run goes on, after the quiet time has passed without a new one, with its own event data; `{{temp.debounceCount}}` says how many runs it stands for. *Separately per* is a placeholder like Rate Limit's *Count per*: `{{event.clid}}` gives each client a quiet time of its own; left empty, all runs of the node are merged. Use it where a flood of events should lead to one reaction, for example one message after a client has stopped switching channels. For the opposite — act on the first event and ignore the rest for a while — use a **Rate Limit** with *At most* 1. A waiting run is kept in memory: a backend restart [interrupts](#when-the-backend-restarts) it, and switching the flow off cancels it. A [test](#testing-a-flow) does not wait.
- **Variable** — set, increment, append, or get a persisted variable. Variables survive between executions. *Scope* decides whose it is: **This flow** (the default) or **Global**, shared by every flow of the virtual server — see [Global variables](#global-variables). The **List Membership** action has the same choice. *Type* says what the variable holds — see [Variable types](#variable-types) — and the node has an **error** output for a value that does not fit.
- **Delay** — wait a fixed time (at most 5 minutes) before the next node. A run waiting in a Delay with nothing else pending behind it goes on after a backend restart, see [When the backend restarts](#when-the-backend-restarts).
- **Loop** — iterate over an array variable (for example the rows of a stored WebQuery result), running the nodes after it once per item.
- **Ask for approval** — stops the run until someone approves or rejects it in the web interface, then goes on at **approved**, **rejected** or **expired**. See [Approval before an action](#approval-before-an-action).
- **Call Subflow** — runs a [subflow](#subflows) with the values you pass in and continues on the output of the exit it reached, or on **error**.
- **Log** — write a line to the execution log at a chosen level; the fastest way to see what a flow actually did.

### Global variables

A flow variable belongs to one flow. When several flows need the same value — one counts joins, another shows the count in a channel name — make it **global**: set *Scope* to **Global** in the Variable (or List Membership) node. Every flow of the same virtual server reads it with `{{global.<name>}}`, and in conditions as `global.<name>`. Another virtual server, even on the same connection, has its own.

- **Created on first write.** A flow that writes a global variable that does not exist yet creates it, just like a flow variable. A name built from placeholders (`seen_{{event.clid}}`) works too.
- **The Global variables card** on the Bot Flows page lists the global variables of the virtual server selected at the top: value, when it last changed, and which flows use it (linked). You can create one there (letters, digits, `_` and `-`), change its value or note, and delete it; a flow that still reads a deleted variable gets an empty value until something writes it again. *Used by* is found by looking through the flows for `global.<name>` and nodes set to Global; a flow that builds the name at run time cannot be matched, the card names those flows below the list.
- **Who can see them:** everyone who may edit bot flows (the **Bot Flows** permission) and has access to that virtual server. They are plain text — no passwords or tokens in here; keep those as [secrets](#secrets).
- **Changing at the same time is safe.** When several runs change the same variable at once (three clients joining together, each counting up), each change waits for the one before it, so none is lost. This holds for flow variables too, and for changes made on the card.
- A variable kept in the manager's database is part of every [backup](Backups); it is deleted together with its server connection.

### Variable types

Every variable — flow or global — has a type: **Text** (the default), **Number**, **Yes/No**, **List** or **JSON**. Variables from before types existed are Text and behave as they always did.

- **A write is checked.** A Number takes only numbers; Yes/No takes true/false, yes/no, ja/nein, 1/0 or on/off and stores `true` or `false`; a List must be a JSON array like `["a","b"]`; JSON takes any valid JSON. Text takes anything.
- **A value that does not fit is not stored.** If the Variable node's **error** output is connected, the run goes on there and `{{temp.lastError}}` holds the reason; otherwise the run stops with that reason in its log.
- **Increment** works on a Number, and on Text as before (text that is not a number counts as 0). **Append** adds to Text, or adds one item to a List. On other types both count as a value that does not fit.
- **Conditions see the type:** `var.count > 5` compares numbers, `var.enabled == true` a Yes/No, `length(var.items) == 2` counts a List.
- **Which type applies:** a flow variable takes the type set in the node that writes it. A global variable keeps the type it has on the Global variables card; the node's type only counts when that write creates it. The card shows the type, lets you change it, and checks a value while you type. Changing the type converts the current value when it fits (`0` becomes `false` for Yes/No) and is refused when it does not.

### Secrets

API keys, tokens and webhook addresses that a flow sends do not belong in the flow: everyone who may edit flows can read a node's settings, and they would travel along in every export. Keep them as **secrets** instead, and write `{{secret.<name>}}` where the value is needed.

- **The Secrets card** on the Bot Flows page lists the secrets of the virtual server selected at the top: name, the hosts each may be sent to, which flows use it and who changed it last. Create one with a name (letters, digits, `_` and `-`; it cannot be changed later), the value and at least one host. The value is stored encrypted and never shown again: you can replace it, change the hosts or the note, or delete the secret, but not read it back. Each virtual server has its own secrets.
- **Only admins** manage secrets: the permission **Secrets for bot flows** is not part of any other built-in role, and a custom role cannot be given it. Anyone who edits flows may still write `{{secret.<name>}}` into a node — they use the value without seeing it.
- **Only where a request is sent.** A secret is filled in only in the URL, the headers and the body of the **HTTP Request** and **Webhook** actions. Anywhere else — a message, a channel name, a variable, a condition — the flow cannot be saved, and the editor names the node and field. Only what is typed into the node counts: a nickname or chat message that contains `{{secret.…}}` stays as it is.
- **Only to the listed hosts.** After the placeholders are filled in, the address must point to one of the secret's hosts (or a subdomain of one, so `discord.com` also covers `ptb.discord.com`). For any other address nothing is sent and the action fails. A secret that does not exist, or cannot be read with the running key, fails the action too.
- **Never in the output.** Every value a run uses is replaced by `***` in the execution log and in error messages, including an answer that repeats it. [Test mode](#testing-a-flow) never reads the values and shows `***`.
- **Switching on.** A flow can only be switched on while every secret it names exists. Deleting a secret that is still in use is allowed — the card names the flows — but their requests fail until a secret with that name exists again.
- Secrets are part of every [backup](Backups) and, like the server credentials, readable after a restore only with the same `ENCRYPTION_KEY`.

### Subflows

When several flows need the same steps — check whether a client is in a server group, look someone up, write the same message — build those steps once as a **subflow** and call it from each flow. Changing the subflow changes it for all of them.

- **Creating one.** On the Bot Flows page choose **New Bot** and set *Type* to **Subflow**. It starts with a **Subflow Start** node and one **Subflow Exit** called *Done*. A subflow has no trigger and no on/off switch: it runs only when a flow calls it. The list marks it with a *Subflow* badge showing its version.
- **Parameters.** In the Subflow Start node, list what the subflow needs, each with a name and a [type](#variable-types). Inside the subflow they are `{{event.<name>}}` (and `event.<name>` in conditions). This means actions that act on `{{event.clid}}`, such as kick, move or a private message, work on the client the caller passes in. A value that does not fit the type ends the call with an error.
- **Exits.** A subflow can have several Subflow Exit nodes, for example *Allowed* and *Denied*. Each has a name and can hand back values, such as a nickname it looked up. Reaching no exit counts as an error.
- **Calling it.** The **Call Subflow** node (category *Subflows*) picks a subflow of the same virtual server and gets a field per parameter, where placeholders work as usual. It has one output per exit of the subflow, named after it, plus an **error** output. After the call, `{{temp.subflow.<value>}}` holds the values the exit handed back and `{{temp.subflow.exit}}` the exit's name. *Store results as* changes `subflow` to another name, for example when a flow calls two subflows.
- **One run.** The subflow runs inside the calling flow's run. Its steps appear in the same entry of the [execution list](#watching-a-flow-run), and they count towards the same [time limit](#how-long-one-run-may-take). Each call also has its own time limit (30 seconds by default, at most 600). When it is reached, or the subflow fails, the call takes the **error** output with the reason in `{{temp.lastError}}`. If that output is not connected, the run stops.
- **Limits.** A subflow may call another subflow, up to five levels deep. Calls that would go in a circle (A calls B, B calls A) cannot be saved.
- **While in use.** A subflow shows which flows call it and carries a version number that goes up whenever its logic changes (moving nodes does not count). The Call Subflow node lists each subflow with its version. It cannot be deleted while a flow calls it. Changes take effect for every caller at once.
- **Imported flows.** If someone who is not an admin changes a subflow, every [approved imported flow](#approving-an-imported-flow) that calls it loses its approval and is switched off, just as if the imported flow itself had been changed.
- **Testing.** A [test](#testing-a-flow) of a flow follows each call into the subflow. A subflow can also be tested on its own: the sample fields are its parameters, and the result ends with the exit it reached and the values it handed back.
- **Sharing.** A flow [exported as a template](#sharing-flows-as-template-files) takes along every subflow it calls, also those called by its subflows. The import creates them as new subflows on the target server, and an admin has to [approve](#approving-an-imported-flow) them before the flow can be switched on.

### Approval before an action

Some actions should not happen on their own — a kick or ban after a report, a channel deletion, a group change. Put an **Ask for approval** node (palette section *Logic*) in front of them: the run stops there and waits until a person decides.

- **Where people decide.** The page **Bot Flows → Approvals** (also reachable from the **Approvals** button on the Bot Flows page, which shows how many are waiting on all your servers) lists the waiting approvals of the server chosen at the top, or with [All servers](#which-servers-flows-you-see) those of every server you have access to: the flow, its server, what triggered it and with which event data, and the actions behind **approved** with their values filled in — for example which client would be kicked and with which reason. The node's own text (placeholders work) appears on top. **Approve** or **Reject**; only the first decision counts. If approvals are waiting on servers you are not looking at, a line says how many and **Show all servers** opens them. Below are the 50 decided last on the server you are looking at (or on all of them), with who decided and when. The page refreshes itself every few seconds and works on a phone.
- **Who may decide.** The permission **Approve flow actions**, held by Server Admin and Moderator by default (not by Bot Operator); admins always may. The node can narrow it to certain roles under *Who may decide*. Every decision is recorded in the [Change Log](Change-Log).
- **Outputs.** **approved** and **rejected** continue at once after the decision. Without a decision the run goes on at **expired** once *Wait at most* has passed (1 minute to 24 hours, 60 minutes by default). Leave an output unconnected and the run simply ends there.
- **Telling people.** Optionally, members of chosen server groups who are online get a private message or a poke when an approval is waiting. A poke is cut to TeamSpeak's 100 characters.
- **The run while it waits.** It is kept in the database, not in memory: it frees its place among the [concurrent runs](#how-many-runs-at-once), the wait does not count towards its [time limit](#how-long-one-run-may-take), and it survives a [backend restart](#when-the-backend-restarts). After the decision it goes on with the variables it had.
- **Where the node may stand.** Only where nothing else of the run waits behind it: not inside a Loop, not in a subflow, not after a Channel Create that moved the bot, and not on an output that has another connection still to run. A run reaching a misplaced node ends with an error there; the editor warns when you save such a flow.
- **Testing.** A [test](#testing-a-flow) does not wait: it goes on at **approved** and marks the step as simulated.
- **History.** Decided approvals are kept as long as the [execution history](#how-long-the-history-is-kept).

## Placeholders and expressions

Any text field in a node can contain `{{...}}` placeholders, resolved when the flow runs:

- `{{event.<field>}}` — data from the trigger event, e.g. `{{event.clid}}`, `{{event.client_database_id}}`.
- `{{temp.<name>.<row>.<field>}}` — a result you stored earlier with a WebQuery action's *Store As*. **It's always a list**, so address the first row explicitly: `{{temp.myResult.0.client_unique_identifier}}`.
- `{{var.<name>}}` — a persisted flow variable.
- `{{global.<name>}}` — a [global variable](#global-variables), shared by the flows of this virtual server.
- `{{secret.<name>}}` — a [secret](#secrets); only in the URL, headers and body of HTTP Request and Webhook actions.
- `{{time.time}}`, `{{time.timestamp}}` and similar — the current time.
- `{{flowId}}`, `{{executionId}}`, `{{configId}}`, `{{sid}}`, `{{triggerType}}` — context about this run.

Placeholders take a pipe **filter**: `{{...|uptime}}` formats a seconds count as `2d 3h 40m`, `{{...|round}}` and `{{...|floor}}` for numbers.

### What each event carries

Which `{{event.…}}` fields exist depends on the event. Measured on TeamSpeak 6 (beta 13.1):

| Event | Fields a flow gets |
|---|---|
| Client Connected | `clid`, `client_database_id`, `client_nickname`, `client_unique_identifier`, `client_servergroups`, `client_type`, `ctid` (the channel joined), `client_country` and about 30 more client properties — **no IP address** |
| Client Disconnected | `clid`, `cfid`, `ctid`, `reasonid`, `reasonmsg` — no nickname, no database ID |
| Client Moved | `clid`, `cfid` (from), `ctid` (to), `reasonid`, `invokerid`, `invokername`, `invokeruid` |
| Server Edited | `invokerid`, `invokername`, `invokeruid` and every changed setting under its own name |
| Channel Edited | `cid`, `reasonid`, invoker fields and every changed setting under its own name |
| Channel Created | `cid`, `cpid` (parent), `channel_name`, `channel_order`, the flags that were set, invoker fields |
| Channel Deleted | `cid`, invoker fields |
| Channel Moved | `cid`, `cpid`, `order`, `reasonid`, invoker fields |
| Channel Description / Password Changed | `cid` only |
| Text Message | `msg`, `targetmode`, `invokerid`, `invokername`, `invokeruid` — the sender is the invoker, there is no `clid` |
| Privilege Key Used | not measured |
| Support Case Taken | `case_id`, `queue_id`, `queue_name`, `clid` (empty when the client is offline), `client_nickname`, `client_unique_identifier`, `client_database_id`, `supporter_nicknames`, `supporter_uids`, `taken_via` (`teamspeak` or `web`), `wait_seconds`, `vip` (`1` or `0`) |
| Recording Started/Stopped | `clid`, `cid` (the client's channel), `client_database_id`, `client_nickname`, `client_unique_identifier`, `client_servergroups`, `client_is_recording` (`1` when started, `0` when stopped) |

A chat command arrives as a text message; its trigger adds `command_name`, `command_args` (and the split forms) and sets `clid` to the sender. What an event does not carry has to be looked up — for a client who left, for example, a WebQuery action can only find what is still stored about them.

A placeholder that finds nothing — a field the event does not carry, a typo in the path — becomes empty text, without an error. The [flow test](#testing-a-flow) lists every placeholder with its value and marks the empty ones, so check a new flow there before switching it on.

**Condition** nodes use expression syntax (not placeholders) with these helpers: `contains`, `startsWith`, `endsWith`, `lower`, `upper`, `length`, `split`, plus two specific to this app — `hasGroup(clientGroups, groupId)` to test group membership, and `count(value)` to count the **rows** of a stored WebQuery result (a plain string length or `.length` would give the wrong answer on an array of row objects).

## Bot Identity

A flow's actions can run under a **separate WebQuery login** — the connection's Bot Identity — so they appear under their own name in TeamSpeak's own logs instead of blurring into your admin connection. Set it on the server connection; leave it unset and the flow uses the admin login.

## The template gallery

New flows can start from a ready-made template you then adjust — a much faster start than a blank canvas. The gallery ships:

**Channel displays:** Clock Channel, Online Counter, Server Stats, Animated Channel Name, Staff Online, Dynamic Server Name.
**Onboarding & channels:** Welcome Message, Support System, Private Channel Creator, Auto Move on Connect, Group Notify, Scheduled Announcements, Sticky Channel, Auto Channel Pool.
**Moderation & ranks:** Auto-Rank, Last-Seen Tracker, AFK Mover, Mute Mover, Idle Kicker, Bad Name Checker, Group Protector, Exclusive Groups, Recording Guard, Bad Channel Name, Inactive Channel Cleaner, Inactive Client Cleaner, Anti-Flood, Anti-VPN.
**Webhook-driven:** Webhook → Server Message, Webhook → Assign Group, Webhook → Update Channel.
**Music:** Music Schedule (switches a music bot between playlists and radio stations by time of day, see [Music Bots → Music schedule](Music-Bots#music-schedule)).

Templates with settings (channel IDs, groups, messages) ask for them in a setup dialog. A flow built that way remembers its template and the values: **Configure template** in the editor reopens the dialog with them and rebuilds the flow from the current version of the template. Nodes you changed by hand are replaced; nothing is stored until you press **Save**. Flows created before this button existed (frontend 3.85.0) don't have it.

**Welcome Message** greets a client who connects with a private message or a poke and can name the number of people online (`{{temp.onlineCount}}`) and of team members online (`{{temp.teamOnline}}`). Two fields decide who the online number leaves out: server groups, for example a bot or AFK group, and this manager's own music bots (they are counted unless you change it). Both are separate from **Ignore Groups**, which only decides who gets no message, from the team number, and from the [online count of the Dashboard](Dashboard#who-counts-as-online) and the widgets. A flow created before these fields existed keeps counting everyone: select its **Get Online Count** node and set *Server groups not to count* and *Don't count this manager's music bots* there, or use **Configure template** if you have not changed nodes by hand, then save.

**Support System** creates a room for everyone who enters the support channel and pokes the supporters. For a waiting line with a fixed order, waiting times and a take-over button, use the [Support Queue](Support-Queue) instead; don't point both at the same channel.

**Recording Guard** reacts when a client starts TeamSpeak's built-in recording ([details](#detecting-recordings)): it warns the client, optionally kicks them, writes a line to the execution log and pokes the server groups you name. Groups and channels listed as *allowed to record* are left alone. The default server group (the one every new client gets) cannot be poked as a group — TeamSpeak refuses it, and the run then ends as failed; warning, kick and log line have already happened by then, because the pokes come last.

**Auto Move on Connect** moves a client who connects into a channel chosen by their server group. There are up to three rules; the first one whose groups match wins. Optionally it only acts when the client arrives in a given channel (for example the default channel), so someone who connects straight into another channel stays there.

**Group Notify** pokes the online members of the server groups you name when a member of a watched group connects, and writes each connect to the execution log. Every online member of a notify group is poked, the client who just connected too if they are in one. A poke text is at most 100 characters, and the default server group cannot be poked.

**Scheduled Announcements** sends up to 10 messages (one per line) to the server chat or to a channel's chat on a schedule: either the next message on each run, in turn, or all of them at once. The turn is kept in the flow variable `announcementIndex`. The setup dialog offers a few schedules; any other one can be set in the cron trigger afterwards.

**Auto Channel Pool** runs the **Channel Pool** node (see [Actions](#actions)) when a client connects, switches channels or leaves, and once a minute for anything missed. It asks for the parent channel, the name with `{n}`, how many to keep free and at most, the channel type, a client limit and whether extra empty channels are removed.

**Sticky Channel** keeps members of the server groups you name in one channel: whoever leaves it, by themselves or moved by someone else, is moved back, and whoever connects into another channel is moved in. TeamSpeak's move event does not say which groups a client has, so the flow reads them with `clientinfo` on every move outside that channel.

**Bad Channel Name** checks the name of every channel that is created or renamed for forbidden words (anywhere in the name, case doesn't matter). By default it only reports: a line in the execution log, a poke to the groups you name and a message to whoever named the channel. Renaming the channel (the new name must be unique and at most 40 characters, the default `Channel {{event.cid}}` is) or deleting it (clients in it go to the default channel) happens only if you choose it. Changing only a channel's description is not checked. A channel named through a query login, this manager's own Channels page included, cannot get that message: the run still ends as completed, with a note in the log.

**Anti-Flood** acts on clients who switch channels too often or write too much in the server chat within a short time, each with its own limit and time window (by default 5 switches in 20 seconds, 5 messages in 10 seconds); you can watch both or one of them. It warns them with a poke (the default), kicks them or bans them for a number of minutes, with a text of your choice, and writes the client's nickname and unique ID to the execution log. Only switches a client makes themselves count, not being moved by someone else; members of the server groups you name and query clients are never acted on. It is built from [Rate Limit](#flow-control) nodes, counted per client, so the counts start afresh when the backend restarts. **Not covered:** chat in other channels and private messages, because TeamSpeak does not send them to the manager's connection.

**Anti-VPN** looks up every connecting client's IP address at a VPN detection service and kicks the client, or bans it for an hour, when the answer says VPN or Tor. Choose the **Provider** in the setup dialog: **vpnapi.io**, **VPNDetection** or **proxycheck.io** set the address and the matching condition themselves; **Custom provider** takes your own address (with `{{ip}}` where the IP goes) and your own condition on the answer, which the flow keeps under `temp.vpn`. The built-in providers answered without a key when the template was built, with tight limits (vpnapi.io and proxycheck.io about 100 lookups a day); a free key from the provider raises the limit. Put the key in a [secret](#secrets) whose allowed hosts include the provider's host, and enter the secret's **name** in the template; the flow sends it where that provider expects it. When the provider fails (an error status, a timeout, a used-up quota) or sends back an answer without the expected field, the client is let in, and the execution log says so: an outage never locks everyone out. The template sends the IP address of everyone who connects to the chosen provider; see [Privacy and Hosting](Privacy-and-Hosting#what-your-own-hosting-adds). A flow built before the provider choice existed keeps working as it is; **Configure template** reopens it as a custom provider with its old address.

**Mute Mover** moves clients who have been muted for a while (microphone, speakers or either, your choice) into a channel, once a minute. Channels you list as exempt are left alone, and query clients are never moved. Because it checks once a minute, a client is moved up to a minute after the threshold.

**Exclusive Groups** keeps server groups mutually exclusive in a fixed priority order (the first group listed wins): on a schedule (every 1, 5 or 60 minutes) over all members, offline ones too, and optionally right when a client connects who is in two or more of them.

**Staff Online** writes the nicknames of the online members of the groups you name into a channel's description, or a text of your choice when nobody is online, once a minute. Clients marked away, clients in an AFK channel you name and query clients are left out; the number can also go into the channel name. The description is rewritten every minute even when it has not changed.

**Dynamic Server Name** keeps the server name current with placeholders, for example the number of clients online, on a schedule (every 1, 5 or 15 minutes). A run that would set the same name writes nothing.

**Inactive Channel Cleaner** runs every hour with the **Inactive Channels** node, **Inactive Client Cleaner** once a day at 04:00 with the **Inactive Clients** node. Both start as a dry run; see below.

### Deleting nodes

- **Inactive Channels** deletes sub-channels of the parent channels you name that nobody has used for a number of days (at least 1). Only the direct sub-channels are looked at. Never deleted: protected channels, channels that hold sub-channels of their own, temporary channels (TeamSpeak removes those itself), and permanent channels unless *Permanent channels too* is on. A channel someone joined since the list was read is refused by TeamSpeak. TeamSpeak counts how long a channel has been empty only since the server started, so the node keeps the last use per channel in the flow's storage: after a restart, an older stored last use counts instead of "empty since the start". A flow that has just been created knows only what the server says, so after a restart it waits the whole time again.
- **Inactive Clients** deletes client database entries (with them the client's groups, permissions and avatar) of clients who have not connected for a number of days. Never deleted: members of the server groups you name (put your admin and staff groups there), clients who are online, and serveradmin.
- Both start as a **dry run**: the execution log lists what they would delete, nothing is deleted. They delete at most **50 per run**; when more are due, the log says so and the rest follows on the next runs. Every deletion is a line in the execution log.
- Switching on a flow with dry run off, or saving a running flow whose dry run you switched off, asks once more. Deleted channels and client entries come back only from a [backup](Backups).

The templates are laid out as a reference for building your own: the main path runs along one row, and branches that end early sit a row above it (from a *true* output) or below it (from *false* or *error*), so no two lines cross or run on top of each other.

## Sharing flows as template files

A flow can be passed to another manager as a file. **Export as template** (in the flow list) saves it as a `.ts6flow.json` file with a name, an id, a version (major.minor.patch) and an optional author and description. Anyone who may edit flows can export. A flow that calls [subflows](#subflows) takes them along in the same file, including subflows they call themselves; the export dialog names them. Inputs and secrets of those subflows are handled like the flow's own, so a channel the flow and a subflow both use is a single input. A subflow can be exported on its own too.

**What the export changes:**

- **Server objects become inputs.** Channels, server and channel groups and music bots that the flow's nodes point at become inputs, which the importer fills in for their own server. The file keeps the object names, so the import can suggest objects with the same name.
- **Secrets are removed.** That covers webhook secrets, HTTP header values, passwords, and tokens in URLs and bodies. The import lists where they have to be entered again. A `{{secret.<name>}}` reference stays, since it holds no value.
- **Some places are only listed.** IDs inside conditions, event filters or raw WebQuery commands cannot be turned into inputs. The export lists them; check them after the import.

**Importing** is for admins only. It always creates a new, disabled flow (plus a new subflow for every subflow the file brings along) and runs in three steps:

1. **File.** The file is checked: format, known node types, at most 1 MB and 500 nodes. The dialog then lists what the flow can do, for example kick, ban, move, send HTTP requests (with the hosts) or run changing ServerQuery commands. Read this list before you go on: an imported flow is someone else's code.
2. **Map.** Pick this server's object for every input. IDs of the exporting server are never used. Lists such as exempt groups may stay empty. Every `{{secret.<name>}}` in the flow is assigned to one of this server's [secrets](#secrets) (one with the same name is preselected); a reference left open keeps the flow switched off until a secret of that name exists.
3. **Test.** The new flow runs in [test mode](Bot-Flows#testing-a-flow) inside the dialog. After a test run it can be switched on from there, or left disabled and opened in the editor. The first time an imported flow is switched on, an admin has to do it (see below).

### Approving an imported flow

An imported flow runs only after an admin approved it, and an admin approves it by switching it on. Until then its card on the Bot Flows page shows **Approval pending**, and anyone else who tries to switch it on is told that an admin has to. Afterwards the card shows who approved it and when; users who may edit flows can then switch it off and on again like any other flow.

The approval belongs to what the flow does. If someone who is not an admin changes it - adds or removes a node, changes a node's settings or how the nodes are connected - the approval is withdrawn, the flow is switched off and an admin has to switch it on again; the editor says so when saving. Moving or renaming nodes does not count, and changes by an admin keep the approval. The approval and the link to the template are kept by the manager itself, not in the flow, so neither can be changed by editing or re-saving the flow. Imported flows that were already approved before this rule kept their approval and show "Approved" without a name.

**Imported subflows** are never switched on, so they are approved separately: their card shows **Approval pending** and, for admins, an **Approve** button. As long as a flow calls an imported subflow that is not approved, the flow cannot be switched on, and the message names the subflows that are missing their approval. A [test](#testing-a-flow) runs them anyway, since it changes nothing. A change to an approved imported subflow by someone who is not an admin withdraws its approval, just as with a flow.

### Updating an imported flow

The manager keeps every template file it imported, by id and version. If you import a file and a flow on the same virtual server came from an earlier version of that template, the first step shows an update panel:

- the installed and the new version, with a note when the file is not newer;
- what the new version can do that the installed flow cannot;
- what the author changed since the installed version;
- how the new version differs from the flow as it is now, including your own edits, which the update does not carry over.

The update takes over the installed flow's mapping, unless the major version changed; then the inputs have to be mapped again. An update is always imported as a new, disabled flow named after the installed one plus the version. The installed flow keeps running unchanged until you switch over and delete it. Flows imported before versions were kept show only the comparison with the installed flow.

Secrets never appear in these comparisons. Flows from the built-in template gallery have no versions and no update panel; use **Configure template** for them.

### Duplicating a flow

**Duplicate** (in the flow list, next to **Export as template**) makes an independent copy of a flow without a file in between. The dialog asks for a name (the original's name plus "(Copy)" to start with) and works like an export followed by an import:

- **Subflows** the flow calls are always copied as new subflows, also the ones they call themselves; the copy never uses a subflow that already exists.
- **Same virtual server:** channels, groups and music bots stay as they are (still changeable in the dialog). Anyone who may edit flows can duplicate here.
- **Another connection or virtual server** is for admins only, like an import. Channels, groups and music bots start empty and have to be picked on the target, with the original object's name shown as a hint. Every `{{secret.<name>}}` is assigned to one of the target's [secrets](#secrets).
- **What is not copied:** the version history and the runs of the original, and secret values such as webhook secrets or passwords in headers (the same ones an export removes). The copy starts with one version marked "duplicated".
- **Approval:** a copy on another virtual server counts as imported, so it and its subflows need an admin's [approval](#approving-an-imported-flow) before they run. On the same virtual server a copy of an imported flow stays marked as imported but needs a new approval; a copy of your own flow is a normal flow.

The copy is always switched off. Afterwards the dialog lists what still needs attention: secrets to enter again, secrets the target does not have yet, and [global variables](#global-variables) the target does not have yet (a flow creates them on its first write). The original stays unchanged.

### The template library

The template library holds flows saved once for the whole manager, independent of any server connection. Use it for a flow you want on several servers without passing files around.

- **Saving:** the bookmark button **Save as template** in the flow list opens a dialog like the export, with a name, an optional author and a description. Anyone who may edit flows can save. The flow is stored exactly like an [export](#sharing-flows-as-template-files): with the subflows it calls, server objects as inputs (with their names as hints) and secrets removed. No secret value is ever kept in the library.
- **Finding it:** **From Template** has two tabs, **Built-in** (the [gallery](#the-template-gallery)) and **My templates**. Every entry shows its version, who saved it and when. An entry stays when the original flow or its server is deleted.
- **Deploying** is for admins only, like an import: **Deploy** opens the [import dialog](#sharing-flows-as-template-files) for the selected server (with [All servers](#which-servers-flows-you-see) it asks which one), with the same three steps (what the flow can do, mapping of channels, groups and secrets, test). The new flow starts disabled and counts as imported, so it and its subflows need an admin's [approval](#approving-an-imported-flow). A template can be deployed as often as needed; every deploy is an independent flow.
- **Saving again:** when saving, **Save as** can replace one of your own entries instead of adding a new one. The entry then gets the next minor version, so a later deploy shows as an [update](#updating-an-imported-flow) of flows deployed from the older version.
- **Files:** every entry can be downloaded as a template file, and an admin can add a template file to the library with **Add file** (checked like an import, secrets removed).
- **Deleting and replacing** an entry is up to the user who saved it, or an admin. Flows deployed from it stay.

Music bots have templates of their own on the music bot page, see [Music Bots](Music-Bots#bot-templates).

## Version history

Every save that changes a flow keeps the saved state as a version, with who saved it and when. Creating, importing and duplicating a flow (with the subflows an import or a duplicate brings along) count as versions too; renaming a flow or saving it unchanged does not. Flows that existed before this feature start with their state at the update as the first version.

- **Versions** in the flow editor's toolbar opens a side panel listing them, newest first, marked as created, imported, duplicated, saved or restored. Each version can get a short **note** afterwards, for example what the change was for; saving itself stays one click.
- **Comparing:** pick one version to see what changed between it and the current one, or pick two to compare them with each other. The comparison lists nodes added, removed and changed (with each changed setting, old and new value) and how many connections were added or removed. Moving nodes does not count as a change, and [secrets](#secrets) never appear.
- **Restoring:** with one older version picked, **Restore** puts it back as a new version; the newer versions stay in the list, so a restore can itself be undone. Unsaved edits in the editor are discarded. A restore goes through the same checks as a save: subflow calls that would go in a circle are refused, a running flow that would start deleting for real asks once more, and an [imported flow](#approving-an-imported-flow) loses its approval when someone who is not an admin restores a version that changes what it does.
- **How many are kept:** the newest 50 versions per flow by default. An admin changes this (5 to 500) on the card described in [How long the history is kept](#how-long-the-history-is-kept); older versions go on the flow's next save, and lowering the value removes them for all flows right away. Deleting a flow deletes its versions. Versions are part of [backups](Backups), like the flows themselves.

Viewing, comparing and restoring versions needs the same right as editing flows.

## Testing a flow

**Test** in the flow editor's toolbar opens a side panel that runs the flow on a sample event and shows what it would do — without changing anything on the server. It runs the flow exactly as it is in the editor: unsaved edits included, and whether the flow is switched on or not.

- **Pick the trigger** (when the flow has several) and **fill in the sample event**: field/value pairs for event and chat-command triggers — the form starts with the main fields the chosen event really carries (see [What each event carries](#what-each-event-carries)) and suggests the others as you type a field name —, body, query and method for a webhook, nothing for a timer. **Use last real run** fills them from the newest real execution of that trigger type.
- The sample goes through the same checks as a real event. Each filter of an event trigger is listed as matching or not, with the sample's value. If the trigger would ignore the sample — a filter that does not match, a message that is not this command, a command bound to another channel — the test says so and runs nothing.
- **The result** is a list of the steps in the order they ran: which branch each condition took (and the error text when an expression could not be evaluated — such a condition counts as false), every placeholder with its value (empty ones highlighted), and for every action what it would have done. Below that: flow variables before and after, and the temp values at the end. Clicking a step jumps to its node; on the canvas, visited nodes carry their step numbers and the connections taken are thicker; unreached nodes have a grey head and, like the connections not taken, dashed lines.
- **Testing the other branch:** each condition in the result offers **Test as true** / **Test as false**, each Switch **Test as case N** / **Test as else**. The test runs again with that condition taking the chosen branch whatever its expression says (it is still evaluated, so an error in it stays visible); such a step is marked *forced*, and **Reset all** goes back to the expressions. A forced condition inside a loop takes that branch in every pass.
- **Subflows:** a [Call Subflow](#subflows) step is followed into the subflow. Its steps appear indented below the call, marked with the subflow's name (deeper calls further indented), and the call step shows the exit it continued at. Variables a subflow changes are listed as `<subflow> › <name>`, so they do not mix with the flow's own. **Test as true/false** is offered only for the flow's own conditions; the subflow's conditions always follow their expression. A subflow open in the editor is tested on its own: fill in its parameters instead of a sample event.
- **Animated channels:** every Animated Channel node of the flow — whichever trigger you test — shows the channel names one cycle would set, as of now (time placeholders filled in). A name that would consist only of spaces is skipped by TeamSpeak's rules; the preview marks it.

What a test does and does not do:

- **Reads are real.** Commands that only read (client list, channel list, group members, server info …) go to the server, so loops and conditions work on real data. A test makes at most 50 such queries and stops with a clear message beyond that — every query counts towards TeamSpeak's flood protection.
- **Nothing is written.** Kicks, bans, moves, messages, pokes, group changes, channel create/edit/delete, server name changes, client database deletions and write commands in a WebQuery action are only described, with their resolved parameters. Bulk actions (AFK mover, idle kicker, poke group, exclusive groups, rank check, temp channel cleanup) show exactly whom they would hit; a rank check looks at no more than 20 clients in a test.
- **No requests leave the manager.** HTTP Request and Webhook actions show the URL, method, headers (credentials masked) and body they would send, with every [secret](#secrets) shown as `***`; an address the manager would refuse is reported as blocked. Without a test response their answer is unknown, so a value stored from it stays empty and is marked **simulated** — as is anything else that would come from a change the test did not make, such as the ID of a channel it would create.
- **A test response** lets a test go on as if the address had answered. Set it in the **Test response** field of an HTTP Request or Webhook node: **Success** with a status code and a body (stored in the node's variable like a real answer, as JSON when it is JSON), an **error status** (400–599), a **timeout** or **no connection**. The last three fail the node like a real failure: its error output is taken with `{{temp.lastError}}`, and a [retry](#trying-an-action-again) setting treats them the same way (an error status of 408, 429, 502, 503 or 504, a timeout and no connection count as passing errors). The step shows which test response was used. The address is still checked first, so a blocked address stays blocked. The test response is saved with the flow but never used by a real run, which always sends the request; it is left out of template exports, and changing it does not cost an imported flow its approval.
- **Music bots are not touched**; the test shows what each voice action would tell which bot.
- **Variables** are read from the stored values; changes stay in the test (a later node of the same test sees them) and are listed as before/after with their type, global ones as `global.<name>`. A value that does not fit its type fails in a test just as in a real run.
- **An approval is not waited for**: the test goes on at **approved** and notes that a real run would wait for a decision.
- **A Delay is not waited for**; the test notes how long it would wait and goes on. An action set to [retry](#trying-an-action-again) is tried once; if it fails with an error a real run would retry, the step says so. A Debounce does not wait either: the test goes on with `{{temp.debounceCount}}` = 1 and notes that a real run would wait. The usual limits still apply: loop caps and the node-visit limit stop a test the same way they stop a real run.
- **A test leaves no trace**: no entry in the execution list, no log rows, no stored variables. Animated Channel nodes run on their own timer once the flow is on; a test only previews their names and renames nothing.

Testing needs the same right as editing flows. The same test is available to scripts as `POST /api/bots/<id>/test`.

## Watching a flow run

Each execution is recorded with its per-node log — the place to look when a flow "did nothing." In the flow editor, **Executions** in the toolbar opens a side panel with the flow's last 50 runs: running, [waiting](#when-the-backend-restarts) in a Delay (with the time it ends), [awaiting approval](#approval-before-an-action) (with the time it expires), completed (with how long it took, and the note *Merged* when a [Debounce](#flow-control) let a later run go on instead), failed (with the error, including runs stopped at the [time limit](#how-long-one-run-may-take)), [interrupted](#when-the-backend-restarts) by a backend restart (with the reason and the node it had started last), [cancelled](#when-the-backend-restarts) because the flow was switched off while it waited, or [dropped](#how-many-runs-at-once) at the concurrency limit, with how many triggers that entry stands for (the count is final once that minute is over). Click a run to see its log line by line, with level and node name; lines written by a [subflow](#subflows) the run called carry its name. The panel refreshes itself every few seconds while it is open, so you can leave it open, trigger the flow, and watch the run appear. Admins and bot operators see it, like the editor itself. Combined with **Settings → Debug → ServerQuery Debug** (which logs the exact command sent and TeamSpeak's exact answer, see [Troubleshooting](Troubleshooting)), it's usually quick to tell a trigger problem from an action problem.

### When the backend restarts

A run lives in the backend process. What happens to it when that process ends — an update, a restart, a crash — depends on where the run is at that moment:

- **Waiting in a Delay with nothing else pending** — no other branch of the flow still to run behind it, not inside a Loop, and not sitting in a channel the run created: the run keeps its place. The execution list shows it as **Waiting**, with the time its Delay ends. After the restart it waits out the rest, then goes on with its variables, and its next action runs once. If the backend only comes back more than 5 minutes after the Delay ended, the run is **Interrupted** instead: its moment has passed. Its [time limit](#how-long-one-run-may-take) keeps counting from the original start, not from the restart.
- **Waiting for an approval:** the run keeps its place however long the backend is away. A decision made before the stop is carried out at the next start; an approval whose time ran out while the backend was down goes on at **expired** right after the start. If the flow was switched off meanwhile the run is **Cancelled**; if the approval node was removed it is **Interrupted**.
- **Anywhere else** — busy with a node, waiting in a Debounce or for an action's next attempt, or in a Delay inside a Loop or with another branch still pending: the run is cut off and shown as **Interrupted**, with the reason and the node it had started last. Open its log to see how far it got.

How much time there is depends on how the backend stops:

- **A regular stop** (stopping or updating the containers, or a scheduled restart) gives runs that are busy with a node a few seconds to finish before the process ends; only what is still running after that is interrupted. Waiting runs do not hold the stop up.
- **A hard stop** (a crash, a killed container, a power cut) gives no time at all; the next start sorts the runs out as above.

**Nothing is repeated by itself.** An action that had already started when the backend stopped is never run again, so a restart does not create a channel or send a message twice. Whether the last action of an interrupted run took effect (say, whether its channel was created) is best checked on the server itself.

**Changes while a run waits** are checked when its Delay ends, with or without a restart in between: if the flow (or its server connection) was switched off, the run is **Cancelled**; if the flow was edited and the Delay node is gone, it is interrupted; otherwise it goes on with the flow as it is now. Deleting a flow removes its runs with it.

A Delay waits at most 5 minutes. Something that has to happen much later is better started by a schedule (a cron trigger).

### How long the history is kept

Every run adds rows to the execution history, and a flow on a busy event trigger can add a lot of them. An admin-only card on the Bot Flows page (**Executions: retention and limit**) sets how long that history is kept — a **retention in days** and a **row cap per table** (the default is 30 days and 50 000 rows). Dropped triggers are kept the same way, as one entry per flow and minute rather than one per trigger. The setting is instance-wide across all flows; anything past the window or the cap is removed automatically about once an hour, and lowering either value prunes right away. There is no need to clear the history by hand. The same card sets how many [versions](#version-history) are kept per flow.

***
v1.45, last edited 25.12.2026
