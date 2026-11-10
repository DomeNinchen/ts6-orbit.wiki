# Raid Protection

A raid is many clients joining a virtual server within a short time, usually with fresh identities and often from the same network or with similar names. TeamSpeak's own flood protection works per address: it stops one address from opening many connections, but a raid spread over many addresses gets past it.

Raid protection watches the joins of a virtual server, records an **incident** when they spike, and can tell your admins in TeamSpeak. **For now it only watches:** it never kicks, bans, moves or restricts anyone.

Open it under **Security → Raid Protection**.

## Setting it up

Raid protection is **off** on every virtual server until an admin switches it on under **Settings** on the page.

It reads the joins from the [Connection Journal](Connection-Journal), so the journal has to record the connection (**Settings → Connections**, *Record who joins*). If it does not, the page says *Sees nothing* and names the setting.

* **With an SSH login** joins arrive at once (*Live*).
* **Without SSH** the client list is read every 15 seconds (*Delayed*): a spike is noticed up to 15 seconds late, and a client who comes and goes in between is not seen.

The first time it is switched on, an **observe-only time** starts (7 days by default, changeable before that first switch-on). It is meant as the time to see what your normal joins look like before raid protection does more than watch.

## The rules

Each rule counts joins within a time window and fires when a number is reached. Every rule can be switched on or off and has its own number and window:

| Rule | Counts |
|---|---|
| **All joins** | every counted join |
| **Same network** | joins from one IPv4 /24 or IPv6 /64 network |
| **Same country** | joins from one country (needs the journal's [GeoIP database](Connection-Journal#the-country-of-an-address); off by default) |
| **Similar names** | nicknames that are the same once digits, punctuation, accents and case are taken away ("Raider12", "raider_7") |
| **New identities** | identities this virtual server has never seen in the journal - a number *and* a share of all counted joins in the window |

The presets **Lax**, **Medium** and **Strict** are starting points. As soon as you change a number, the page shows *Own values*.

**Choose the numbers from your own server.** A server with a weekly event at 20:00 has spikes that a small community server never has. Look at the connection journal around your busiest times, and keep the thresholds clearly above what normal evenings reach. During the observe-only time the incident list shows you what would have counted.

## Who never counts

These clients are left out of the counting and out of the incidents:

* members of the **exempt server groups** you choose,
* members of [protected groups](Server-and-Channel-Groups#protected-groups),
* supporters of an enabled [support queue](Support-Queue),
* ServerQuery clients and this manager's own music bots,
* **known members**: clients with at least a number of earlier sessions in the journal (3 by default; 0 switches this off).

## After a restart or an outage

When the TeamSpeak server restarts or the network was down, everyone reconnects at once - which looks exactly like a raid. So no incident starts for a few minutes (**Pause**, 5 by default):

* after the TeamSpeak server started (raid protection asks the server how long it has been running), and
* after the manager could see the server again - after its own restart, an outage, or the SSH connection coming back.

Joins from before the end of a pause never count. The page shows a running pause, its end and the reason.

The same goes for clients the manager missed while it could not look: they are written into the journal afterwards but are never counted as a burst.

## Incidents

An incident starts when a rule fires and stays open while rules keep firing. It closes after the longest window of the enabled rules has passed without a new hit (plus a little time for the 15-second polling).

The list on the page shows each incident with its start, the rules that fired ("12 from network 203.0.113.0/24 · 12 new identities") and the number of clients. Opening one shows the clients that joined during the spike: nickname, join time, country, whether the identity is new or was seen before, and their address for users who may see client addresses.

A running incident survives a restart of the manager: it goes on afterwards, and nobody is notified twice.

## Notifications

On a new incident the manager can **poke** or **send a private message** to the members of chosen server groups who are online at that moment (at most 10). The text can use `{server}`, `{rules}` and `{clients}`; a poke is cut to 100 characters. The message goes out under the [bot identity](Bot-Flows#bot-identity) if one is set up, otherwise under the main connection. The incident shows how many were reached and, if nobody was, why.

## Keeping it

Closed incidents are kept for 90 days by default; the number of days is set under **Settings** and applies to every virtual server. Running incidents are never removed.

## Who can do what

* Seeing the page and the incidents needs the permission to **kick clients** (Moderator, Server Admin, Admin by default), and access to that virtual server ([Users and Roles](Users-and-Roles#server-access)).
* Client addresses and the networks a rule fired for are only shown to users who may see client details.
* Switching it on and changing the settings is for admins only.

***
v0.1, last edited 10.11.2026
