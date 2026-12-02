# Rank System

The rank system gives server groups for **active time** on a virtual server: whoever has collected enough hours reaches a tier and gets its server group. Unlike the older [Auto-Rank flow](Bot-Flows#the-template-gallery), it does not simply count how long someone is connected. Time spent idle, muted or away can be left out, and some server groups can collect time faster or slower than others.

Open it under **Management → Rank System**.

## Setting it up

The rank system is **off** on every virtual server until it is switched on on the page. Everything on the page is per virtual server: tiers, rules and the counted times of one server have nothing to do with another.

1. Add the **tiers**: from how many hours on a client gets which server group.
2. Decide **what counts as active** (see below) and whether lower tier groups are taken away.
3. Optionally add **multipliers**, **excluded groups** and **rank loss**.
4. Switch it on and save.

If an Auto-Rank flow still runs on the same virtual server, switching on is refused: take its times over first (see [Taking over Auto-Rank flows](#taking-over-auto-rank-flows)).

## How time is counted

At a fixed interval (every 60 seconds by default, changeable from 30 seconds to an hour) the manager reads the client list of the virtual server **once** and adds the time since the last reading to every client who is active at that moment. It does not ask TeamSpeak about each client separately, so a busy server costs the same single request per interval.

Only time while the manager is running and can reach the server counts. While it is stopped, being updated or cannot reach TeamSpeak, nobody collects time - the page says so, and shows when the client list was last read and the last reading error, if there is one.

A client connected several times with the same identity counts once.

## What counts as active

Each of these rules can be switched off:

* **Idle** - a client without activity for longer than the idle limit (30 minutes by default) does not count. TeamSpeak resets a client's idle time when it speaks, writes in a chat or changes its status (mute, away). Someone who only listens - to a music bot, for example - becomes idle as well. A client with an open microphone that sends all the time stays active.
* **Muted** - a client whose microphone **or** speakers are muted does not count.
* **Away** - a client marked away does not count.

Query clients (the manager's own connections among them) never count.

## Tiers

A tier is a number of hours and a server group. When a client's time reaches a tier, it gets that group.

* **Take away the groups of lower tiers** (on by default): on reaching a tier, the groups of the tiers below it are taken away, so a client holds one tier group at a time. A **higher** tier group given by hand is never taken away, and neither is a group a client holds as a [temporary membership](Server-and-Channel-Groups#temporary-memberships).
* The virtual server's default group and [protected groups](Server-and-Channel-Groups#protected-groups) cannot be tier groups.
* The connection that gives the groups is the Bot Identity when the connection has one, otherwise the main login. If TeamSpeak refuses a group (it was deleted, or the login lacks the power to give it), the page names the group and the reason, and the rank system stops trying it until the settings are saved again.

## Multipliers

Members of a server group can collect time faster (a factor of 2 doubles it) or slower (0.5 halves it). When a client is in several groups with a factor, the **highest** one counts; a client in none of them collects at the normal rate. Tier groups cannot carry a factor, so reaching a tier never speeds up the next one.

The tiers use this weighted time; the unweighted active time is kept as well.

## Excluded groups

Members of excluded groups never collect time and never get a tier group - useful for bots, admins or anyone who should stay out of the ranking.

## Losing a rank

Off by default. When it is on, a client who has had no active time for the set number of days drops **one** tier: their time goes down to the start of the tier below, and their groups change with it, also while they are offline. Every further period of the same length without activity costs another tier. Before changing an offline client's groups, the manager checks that the client's database entry still belongs to the same identity.

## Taking over Auto-Rank flows

Flows with a **Rank Check** node (the Auto-Rank template) count connected time in their own variables. The page lists such flows on the virtual server and offers to take their times over once:

* a preview shows how many clients get a higher time and the times per client;
* per client the **highest** time across all these flows is taken, not their sum, because several flows counted the same hours;
* a client keeps the rank system's own time when that is higher, so taking over twice does not count anything twice;
* the flows still running are switched off in the same step - next to the rank system they would keep handing out groups the rank system takes away.

The old times are connected time: they include idle, muted and away time. From the takeover on they count as active time.

Flows with a Rank Check node keep working as before if you do not use the rank system.

## What is kept

Per virtual server the manager keeps each counted client's database ID, unique ID, last nickname, the counted times and when they were last seen and last active, plus a record of every change to a time that was not counted (a takeover, a rank loss). When a client is deleted from the [Client Database](Client-Database) through the manager, its rank data goes with it. When a virtual server is deleted, its rank system is switched off and the times stay.

Promotions and rank losses appear in the manager's server log; saving the settings and taking times over appear in the [Change Log](Change-Log).

## Who can do what

The page needs the permission **Rank system** (see [Users and Roles](Users-and-Roles)). Because whoever sets the tiers decides which server groups the manager hands out, it is one of the permissions that can raise privileges: Server Admin holds it by default, a role of your own can never hold it. If you had already changed the Server Admin role before the rank system came, tick the permission there under **Settings → Roles**.

***
v0.1, last edited 02.12.2026
