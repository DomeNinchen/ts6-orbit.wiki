# Self-Service Portal

The **self-service portal** is an optional area for ordinary TeamSpeak users, apart from the admin interface. A user signs in with their TeamSpeak identity, without a password, and sees only their own data. A portal sign-in never reaches the admin interface, and the portal has nothing to do with the web users of [Users and Roles](Users-and-Roles).

Right now the portal shows the user's own profile. More functions for users are planned and will appear here as they arrive.

## Switching it on

An admin opens **Self-Service Portal** in the navigation. The page belongs to the selected virtual server: each virtual server has its own settings, and the portal is **off** until an admin switches it on there.

| Setting | What it does |
|---|---|
| **Portal on** | Off answers every portal request of this virtual server as if the portal did not exist; users who are signed in see that it is switched off. Turning it on again lets their sign-ins work again while they are still valid. |
| **Who may sign in** | Members of the ticked server groups only. Nothing ticked lets every identity on the virtual server in. The groups are checked when the code is requested and again whenever the profile is opened, so taking a user out of the group closes the portal for them. |
| **Message with the code** | The private message the code arrives in. `{code}` is replaced by the code; the message must contain it. **Default text** puts the original English text back. The sender shown in TeamSpeak is the nickname of the connection's query login. |

The page also shows the address to give your users: the manager's own address followed by `/portal`.

Every change on this page appears in the [Change Log](Change-Log).

## How a user signs in

1. The user stays connected to the TeamSpeak server and opens the portal address in a browser.
2. They type their nickname exactly as TeamSpeak shows it (TeamSpeak adds a digit when a name is taken twice, e.g. `Name1`) or their unique ID, and ask for a code.
3. The portal sends a one-time code as a private message in TeamSpeak, to every connection of that identity at once. Typing the code in the portal signs them in.

The first sign-in links the identity to the portal; there is no separate registration. The link belongs to the virtual server, so the same identity on another virtual server is a separate link.

What to expect:

* **The user must be online.** The code only travels as a private message to a connected client. No SSH login and no music bot are needed for it.
* **The page always answers the same way.** Whether the name is unknown, offline, not allowed or online, the page says the same thing: if this identity is online and may use the portal, a message has arrived. Nobody can find out through the portal who exists on the server.
* **Codes** have eight characters without look-alikes such as 0 and O, are valid for 10 minutes and once only. Upper or lower case, spaces and dashes do not matter when typing. A code is only kept until it is used or runs out, and a restart of the backend ends the sign-ins still waiting for their code.
* **Limits:** a few codes per identity within a quarter of an hour, a few tries per code, and a limit per address for sign-in attempts. Whoever hits one is asked to wait a few minutes.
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

The portal is part of the normal frontend and backend; there is nothing extra to run. It is reached under the same address as the manager, so a reverse proxy in front needs no extra rule for it. If you limit the admin interface to certain addresses at the proxy, keep in mind that portal users come from anywhere: the portal page and the backend's portal requests must stay reachable for them while the rest can stay limited. See [Deployment](Deployment#behind-nginx-traefik-or-caddy).

What the portal keeps:

* **In the user's browser:** only the portal sign-in, under its own key (see [Privacy and Hosting](Privacy-and-Hosting#what-the-app-keeps-in-the-browser)).
* **In the manager's database:** per linked identity its unique ID, nickname, database ID on the TeamSpeak server and the times of linking and last sign-in, plus the sign-ins themselves. Unlinking removes them.

## When TeamSpeak is not reachable

Signing in and the profile both need the connection to TeamSpeak. While it is down, the portal tells the user to try again later; signed-in users stay signed in.

***
v0.1, last edited 01.12.2026
