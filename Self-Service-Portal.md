# Self-Service Portal

The **self-service portal** is an optional area for ordinary TeamSpeak users, apart from the admin interface. A user signs in with their TeamSpeak identity, without a password, and sees only their own data. A portal sign-in never reaches the admin interface, and the portal has nothing to do with the web users of [Users and Roles](Users-and-Roles).

Right now the portal has one function, the user's own profile. It is built for more: each further function gets a tab of its own, and you decide per virtual server whether it is on and for which server groups. They will be described here as they arrive.

## Switching it on

An admin opens **Self-Service Portal** in the navigation. The page belongs to the selected virtual server: each virtual server has its own settings, and the portal is **off** until an admin switches it on there.

| Setting | What it does |
|---|---|
| **Portal on** | Off answers every portal request of this virtual server as if the portal did not exist; users who are signed in see that it is switched off. Turning it on again lets their sign-ins work again while they are still valid. |
| **Who may sign in** | Members of the ticked server groups only. Nothing ticked lets every identity on the virtual server in. The groups are checked when the code is requested and again whenever the profile is opened, so taking a user out of the group closes the portal for them. |
| **Message with the code** | The private message the code arrives in. `{code}` is replaced by the code; the message must contain it. **Default text** puts the original English text back. The sender shown in TeamSpeak is the nickname of the connection's query login. |
| **Links for your users** | Optional addresses of your privacy policy and legal notice. They appear at the foot of every portal page, the sign-in page included. Only complete `https://` or `http://` addresses are accepted. |
| **Functions** | Which functions of the portal are on and for whom; see [Functions and who may use them](#functions-and-who-may-use-them). |

The page also shows the address to give your users: the manager's own address followed by `/portal`, and a short note on what being public means for the setup in front of the manager (see [Hosting](#hosting)).

If a server group you had ticked no longer exists on the TeamSpeak server, it stays in the list as "Group #… (no longer on the server)", still ticked, so you can take it out. As long as it is ticked it still counts: a list with only that group lets nobody in.

Every change on this page appears in the [Change Log](Change-Log).

## Functions and who may use them

Each function of the portal is a tab at the top of the portal page, with an address of its own (`/portal/<function>`), so a user can bookmark it; a link to it still works after signing in.

* **My profile** is always on for everyone who may sign in.
* **Every further function starts switched off** on every virtual server, so nothing appears in a public portal before you decided it should. Switch it on in the **Functions** list of the admin page.
* **Who may use a switched-on function:** with no server group ticked, everyone who may sign in; otherwise only members of the ticked groups. The portal's own **Who may sign in** applies on top.
* **Checked on every request.** The portal asks TeamSpeak for the user's server groups whenever a function is used, so taking someone out of a group closes the function for them at once. Users only see the tabs they may open.

## How a user signs in

1. The user stays connected to the TeamSpeak server and opens the portal address in a browser.
2. They type their nickname exactly as TeamSpeak shows it (TeamSpeak adds a digit when a name is taken twice, e.g. `Name1`) or their unique ID, and ask for a code.
3. The portal sends a one-time code as a private message in TeamSpeak, to every connection of that identity at once. Typing the code in the portal signs them in.

The first sign-in links the identity to the portal; there is no separate registration. The link belongs to the virtual server, so the same identity on another virtual server is a separate link.

What to expect:

* **The user must be online.** The code only travels as a private message to a connected client. No SSH login and no music bot are needed for it.
* **The page always answers the same way.** Whether the name is unknown, offline, not allowed or online, the page says the same thing: if this identity is online and may use the portal, a message has arrived. Nobody can find out through the portal who exists on the server.
* **Codes** have eight characters without look-alikes such as 0 and O, are valid for 10 minutes and once only. Upper or lower case, spaces and dashes do not matter when typing. A code is only kept until it is used or runs out, and a restart of the backend ends the sign-ins still waiting for their code.
* **Limits:** a few codes per identity within a quarter of an hour, a few tries per code, and a limit per address for sign-in attempts. Renewing a sign-in in the background counts separately and has a higher limit, so many signed-in users behind one address (a mobile network, a LAN party) do not use up the sign-in attempts. Whoever hits a limit is asked to wait a few minutes.
* **The sign-in page says what happens:** that the code comes as a private message, what the operator keeps and what the browser keeps.
* **A sign-in lasts 7 days** without being used, then the user asks for a new code. **Sign out** ends it at once.

## My profile

After signing in the user sees their own data: nickname, whether they are online right now, their server groups, their unique ID and since when the identity is linked. Nothing in the portal can change anything on the TeamSpeak server. The server groups are read from TeamSpeak each time, so they are also shown while the user is offline.

## Linked identities

The second card of the admin page lists every linked identity of the virtual server with nickname, unique ID, when it was linked and the last sign-in. **Unlink** signs that identity out of the portal at once. It can link again with a new code, as long as the portal lets it in. To keep someone out for good, take them out of the allowed server groups (or switch the portal off).

## Kept apart from the admin interface

The portal is built so that a mistake on one side cannot open the other:

* A portal sign-in is a different kind of sign-in from a web user's. The admin interface refuses it on every page and every live connection, and the portal refuses an admin's sign-in.
* Portal users are stored on their own, not as web users with a role, so no role setting can turn one into an admin.
* A visitor of the portal address only downloads the portal itself; the pages and code of the admin interface are not delivered to them.
* An admin cannot link their own TeamSpeak identity to their web account.

## Hosting

The portal is part of the normal frontend and backend; there is nothing extra to run. It is reached under the same address as the manager, so a reverse proxy in front needs no extra rule for it. Two things matter once it is public:

* **The visitor's real address.** The sign-in limits count per address, so behind a reverse proxy `TRUST_PROXY` must match your setup (**Settings → Network** shows whether it does). Otherwise all users share one limit and lock each other out.
* **Keeping the admin interface private.** The proxy can let only the portal through from outside; which paths that takes is in [Deployment → A public self-service portal](Deployment#a-public-self-service-portal).

What the portal keeps:

* **In the user's browser:** only the portal sign-in, under its own key (see [Privacy and Hosting](Privacy-and-Hosting#what-the-app-keeps-in-the-browser)).
* **In the manager's database:** per linked identity its unique ID, nickname, database ID on the TeamSpeak server and the times of linking and last sign-in, plus the sign-ins themselves. Unlinking removes them.

## When TeamSpeak is not reachable

Signing in and the profile both need the connection to TeamSpeak. While it is down, the portal tells the user to try again later; signed-in users stay signed in. What exactly went wrong (TeamSpeak's own message, the server's internal address) only goes to the manager's log, never to the visitor.

***
v0.2, last edited 01.12.2026
