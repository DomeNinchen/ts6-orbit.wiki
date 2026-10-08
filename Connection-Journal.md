# Connection Journal

The **Connection Journal** (sidebar, *Security*) lists who signed in to this web interface and who joined a TeamSpeak server, from which address, and whether it worked. It is for admins only and records on its own - the web side needs nothing switched on, the TeamSpeak side works for every connection unless you turn it off for it. It is also the place to see who is trying passwords against your installation.

A country lookup for the addresses and blocking an address are not part of it yet.

## What is recorded

### The web interface

Every one of these is one row, successful or not:

| Event | What it is | Reasons you may see |
|---|---|---|
| **Sign-in** | the password step | no such account, account disabled, a single-sign-on account (it has no password), wrong password; for a success "password correct, second factor still needed" or "trusted device, second factor skipped" |
| **Second factor** | the code step of two-factor login | wrong code, expired or invalid step; for a success, "signed in with a recovery code" |
| **Single sign-on** | a sign-in through your identity provider | not configured, invalid or expired state, no account id sent, the provider's answer refused, account disabled |
| **Rate limit** | a request the sign-in limit turned away | too many sign-in attempts from this address (or too many token refreshes) |

Each row carries the time, the **address**, the account name, the browser (shown as, say, "Firefox 130 · Windows") and the reason. The rate-limit event is written once per address and minute, however many requests the limit keeps refusing.

Not recorded: the token refresh a signed-in browser does every quarter of an hour, and anything inside the app after the sign-in.

**About the account name.** For an account that exists it is that account. For a name nobody has, it is **what was typed** - marked "unknown" in the list. People sometimes paste their password into the name field, so such a row can contain one. Treat the journal like the sensitive data it is, and keep it only as long as you need it (see below).

### TeamSpeak

One row per **client connection**: the nickname, the unique ID, the address, the client's version and platform, which connection and virtual server, when it joined and - when it has left - when, how long it stayed and the reason TeamSpeak gave (`leaving`, `connection lost`, ...). A client that is still there shows as *online now*.

How the joins are seen depends on the connection, and **Settings → Connections** has a *Record who joins* switch for each of them:

* **With an SSH login** the app listens to the server's live events. Nothing is missed, however short the visit, and every end comes with its reason. TeamSpeak's event carries no address, so each join is followed by one question to the server for it.
* **Without SSH** (or while it is down) the app asks the server who is there every 15 seconds. A client that joins and leaves between two questions is not seen, and the end of a session has no reason - the page shows "the end was not seen".
* **With neither an API key nor an SSH login** there is nothing to ask the server with; the *Settings* tab of the page says so.

What cannot appear: a connection the server **refuses** - a banned client, flood protection - leaves neither an event nor a log line on the server, so the journal never hears of it.

Not recorded by default, each with a switch on the page's *Settings* tab:

* **ServerQuery clients** - other tools, and this app's own connections. Every request the app makes to a server is one, so with this on the journal gets very busy.
* **This app's own music bots**, recognised by their unique ID - a bot that reconnects would add a row every time.

The journal's own SSH sessions are never recorded.

When the app restarts, clients that stayed keep their row; the ones that left meanwhile are closed as "the end was not seen". If recording is switched off for a connection (or the whole journal) while clients are on it, their rows are closed as "still there when recording stopped".

## Reading it

The page opens on the last seven days. Above the list:

* a search for part of an **account name, nickname, unique ID, connection name or address**,
* the **period** (24 hours, 7 days, 30 days, everything),
* the **source** (web or TeamSpeak), the **event** and the **result**,
* for TeamSpeak, the **server** connection (when there is more than one) and **Online now**, which keeps just the clients on a server right now,
* an **address chip** - click any address in the list and the list narrows to exactly that address; the chip's cross or *Reset filters* takes it away.

Click a column heading to sort by it (time, source, event, result, account, address, details); a second click reverses it. The list is sorted and paged by the server, 25, 50, 100 or 200 entries at a time, so it stays fast on a large journal, and it refreshes itself every 15 seconds. Addresses sort as text, not by number.

The **By address** tab shows the same entries as one line per address: how many entries it has, how many failed and succeeded, how many different accounts were tried from it, and when it was last seen. It uses the same filters. An address with dozens of failures and a dozen different account names is a guess-the-password attempt; the same address with one account and a few failures is somebody mistyping.

## The address

On the web side the address is the one the backend works out from the proxy in front of it - if that is not set up right, the journal shows your proxy instead of the visitor. **Settings → Network** checks it, and [Deployment](Deployment#the-visitors-address-behind-a-reverse-proxy) explains `TRUST_PROXY`.

On the TeamSpeak side it is the address TeamSpeak reports for the client, and only if the account the app uses may see it (the permission `b_client_remoteaddress_view`; the default admin has it). When it may not, the address column says "unknown" and the page's *Settings* tab names the permission. Behind a NAT or a Docker network, TeamSpeak sees what the connection came from: with the server in a container, that can be the Docker gateway.

## Keeping it

The **Settings** tab of the page:

* **Record sign-ins and joins** - the master switch. Off, nothing new is written, on the web or on TeamSpeak; what is stored stays until it is pruned or cleared.
* The two switches for **ServerQuery clients** and **own music bots**, described above.
* **Keep for (days)** - 30 by default, 1 to 365.
* **Keep at most (entries)** - 100 000 by default, 1 000 to 1 000 000. Beyond it the oldest entries go first, whatever their age.
* The journal is pruned every hour, once at start, and **at once** when you save the settings.
* **TeamSpeak servers watched** lists each virtual server that is being watched - by live events or every 15 seconds - with how many clients are on it, and says why one cannot be: no API key and no SSH login, SSH refused, the server not answering, or no permission to see addresses.
* **Clear the journal** deletes everything after a confirmation; the page says how many entries are stored and how old the oldest is.

Addresses are personal data in many places, so how long to keep them is your decision. This page is not legal advice; [Privacy and Hosting](Privacy-and-Hosting#what-the-server-keeps-about-sign-ins) lists everything the app stores.

***
v0.2, last edited 08.10.2026
