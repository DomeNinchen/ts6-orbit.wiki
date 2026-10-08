# Connection Journal

The **Connection Journal** (sidebar, *Security*) lists who signed in to this web interface, from which address, and whether it worked. It is for admins only and records on its own - there is nothing to switch on first. It is also the place to see who is trying passwords against your installation.

What it covers today is the sign-in of the web interface itself. TeamSpeak logins, a country lookup for the addresses and blocking an address are not part of it yet.

## What is recorded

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

## Reading it

The page opens on the last seven days. Above the list:

* a search for part of an **account name or an address**,
* the **period** (24 hours, 7 days, 30 days, everything),
* the **event** and the **result**,
* an **address chip** - click any address in the list and the list narrows to exactly that address; the chip's cross or *Reset filters* takes it away.

Click a column heading to sort by it (time, event, result, account, address, details); a second click reverses it. The list is sorted and paged by the server, 25, 50, 100 or 200 entries at a time, so it stays fast on a large journal. Addresses sort as text, not by number.

The **By address** tab shows the same entries as one line per address: how many entries it has, how many failed and succeeded, how many different accounts were tried from it, and when it was last seen. It uses the same filters. An address with dozens of failures and a dozen different account names is a guess-the-password attempt; the same address with one account and a few failures is somebody mistyping.

## The address

The address is the one the backend works out from the proxy in front of it - if that is not set up right, the journal shows your proxy instead of the visitor. **Settings → Network** checks it, and [Deployment](Deployment#the-visitors-address-behind-a-reverse-proxy) explains `TRUST_PROXY`.

## Keeping it

The **Settings** tab of the page:

* **Record sign-ins** - the master switch. Off, nothing new is written; what is stored stays until it is pruned or cleared.
* **Keep for (days)** - 30 by default, 1 to 365.
* **Keep at most (entries)** - 100 000 by default, 1 000 to 1 000 000. Beyond it the oldest entries go first, whatever their age.
* The journal is pruned every hour, once at start, and **at once** when you save the settings.
* **Clear the journal** deletes everything after a confirmation; the page says how many entries are stored and how old the oldest is.

Addresses are personal data in many places, so how long to keep them is your decision. This page is not legal advice; [Privacy and Hosting](Privacy-and-Hosting#what-the-server-keeps-about-sign-ins) lists everything the app stores.

***
v0.1, last edited 08.10.2026
