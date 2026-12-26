# Users and Roles

Six built-in roles, all except Admin scoped to the server connections you assign them. What each may do by default:

| Role | Can do |
|---|---|
| **Admin** | Everything, including settings and user management |
| **Server Admin** | Everything on the assigned servers that is not instance- or app-wide, except Bot Flows |
| **Moderator** | Viewer, plus poking, messaging, moving, kicking and banning clients, reading the ban list and handling complaints |
| **Bot Operator** | Viewer, plus full control of Bot Flows and Music Bots on assigned servers |
| **Music Operator** | Viewer, plus Music Bots only |
| **Viewer** | Read-only, on assigned servers |

All but Admin can be changed, and you can add roles of your own: see [Changing roles and adding your own](#changing-roles-and-adding-your-own).

Every TeamSpeak action of the web interface goes through the connection's own query login, so the TeamSpeak server cannot tell the web users apart: what a role may do is decided by this app alone, and it checks every request against the role.

The roles here are for people who administer the server through this web interface. Ordinary TeamSpeak users do not need a web account: they can sign in to the separate [Self-Service Portal](Self-Service-Portal) with their TeamSpeak identity, which never reaches the admin interface.

Assign which server connections - and which virtual servers on them - a non-admin may use per user, in **Settings → Users → Server Access** ([Server access](#server-access)). Without at least one assigned server they will see nothing after logging in.

**Safety rails, enforced on the server and not merely hidden in the UI:** an admin cannot remove their own admin role, disable or delete their own account, and the last remaining active admin cannot be demoted, disabled or deleted by anyone.

**Sign-in options:** local accounts, two-factor authentication (TOTP with one-time recovery codes, optional for every role, with a 15-day trusted-device option), and Single Sign-On through any standard OpenID Connect provider — Authentik, Keycloak, Authelia, Zitadel and others — configured under Settings → SSO. A first-time SSO login is always created as a Viewer; promote manually.

## What each role sees

Each role is a set of individual permissions, one per kind of action (kick clients, change group membership, manage privilege keys, ...); the list below is what the built-in roles hold until you change them. The navigation, the pages and their buttons only offer what the role holds, and the backend enforces the same limits itself: a request the role does not hold a permission for is refused on the API as well - reads included, not only changes - so nobody gets at it by calling the address directly. Anything no permission names stays with the admin.

* **Viewer** — the [Dashboard](Dashboard), [Channels](Channels), [Clients](Clients), [Support Queue](Support-Queue) and [Icons](Icons) pages, all read-only, and their own **Settings → Account** and **WebGui** tabs.
* **Music Operator** — the same, plus **Music Bots** ([Music Bots](Music-Bots)), including the library, playlists and radio stations.
* **Bot Operator** — the same, plus **Bot Flows** ([Bot Flows](Bot-Flows)). Approving or rejecting what a flow [asks approval for](Bot-Flows#approval-before-an-action) is not part of it.
* **Moderator** — the Viewer's pages, plus on [Clients](Clients) poke, message, move, kick and ban (single and for a selection), taking, removing and closing cases in the [Support Queue](Support-Queue), the [Raid Protection](Raid-Protection) page with its incidents and its emergency stop (without client addresses; switching it on, switching it to acting and its settings stay with the admin), the ban list on **Bans** (reading only; adding and lifting rules is not part of it) and **Complaints** ([Moderation](Moderation)), and deciding on [flow approvals](Bot-Flows#approval-before-an-action) (**Approve flow actions**). Client details with the IP address, groups and permissions are not part of it.
* **Server Admin** — on the assigned servers: everything of the Moderator, plus client details, the [Client Database](Client-Database), adding and lifting bans, creating, editing and deleting channels, server and channel groups and their members ([Server and Channel Groups](Server-and-Channel-Groups)), [Permissions](Permissions), [Tokens](Tokens-and-Passwords), [Files](Files), uploading and deleting icons, Offline Messages, **Advanced Settings** of the virtual server, the [Rank System](Rank-System), the Music Bots and the [Telegram Bot](Telegram-Bot).
* **Admin** — everything else: Virtual Servers (create, start, stop, delete), Statistics, the [Connection Journal](Connection-Journal), the [Change Log](Change-Log), [Backups](Backups), Server Logs, the [Query Console](Query-Console), Instance, Automatic Groups, Server Maintenance, the music request history, the server connections with their API keys, the [secrets for bot flows](Bot-Flows#secrets), the embed widgets and public server pages (their permission can be given to other roles) and all of Settings.

**Choose with care.** Several permissions let their holder raise privileges on the TeamSpeak server - group membership and group rights, permissions, privilege keys, files, bot flows, which can send any query command, and the rank system, which hands out the server groups set as its tiers. The user list and the Roles tab mark them. By default they are part of Server Admin (bot flows of Bot Operator) and never of Moderator; a role of your own can never hold them.

**Protect your admins first.** Moderators and Server Admins can kick, ban and move any client except members of server groups an admin marked as **protected** ([Protected groups](Server-and-Channel-Groups#protected-groups)). No group is protected until you mark one; when you give one of these roles, the dialog names the account's connections that have no protected group yet.

The server log stays with the admin because it carries the clients' IP addresses. Requests on the instance itself (virtual server 0) are refused for every role but admin.

Changes made through the interface, by any role, land in the [Change Log](Change-Log) - including attempts the role check refused, which show there as *denied* ([what is left out](Change-Log#what-is-recorded)). While it is switched on, a change to users, roles or server access is refused if its entry cannot be written.

A server connection added **without an API key** offers only the music bots and what runs over the voice connection, whatever the role — see [Getting Started](Getting-Started#what-webquery-is-and-why-it-has-to-be-on).

## Managing users

**Settings → Users** (admins only) lists every account with its role, whether it is enabled, and when it last signed in. Accounts that come from single sign-on carry an *SSO* badge.

* **Add User** asks for a username, a display name, a password and a role (Viewer by default).
* **The role** is a menu in the row (the built-in roles, then your own), **Enabled** a switch: a disabled account cannot sign in. On your own row both are locked. Picking another role first shows what it may do on the assigned servers, and the change is only saved once you confirm it; **Add User** shows the same list under the role field. A role change takes effect on the account's next request, without signing it out.
* The row's buttons: **Edit** (username, display name and [profile picture](#your-own-account)), **Server access** (only for non-admins — an admin sees every server), **Sessions**, **Reset password** (at least 6 characters; it replaces the password at once) and **Delete**, which asks first and is permanent.
* **Sessions** lists one entry per device or browser the account is signed in on. **Revoke** forces that device to sign in again; **Revoke All** does it for all of them. Revoking your own current session signs you out too.

## Changing roles and adding your own

**Settings → Roles** (admins only) lists every role with how many permissions it holds and how many accounts have it.

* **Built-in roles** — open one to tick what it may do, from the full list of permissions. A changed role is marked *changed* and gets a button to reset it to its defaults. Admin cannot be changed, and the built-in roles keep their names and cannot be deleted.
* **Roles of your own** — give one a name and tick its permissions; it then appears in the role menu of **Settings → Users** like the built-in ones. It can hold any permission except those that let someone raise privileges (see *Choose with care* above), which cannot be ticked. A role can only be deleted once no account has it any more; the message names the accounts that still do.

A change applies to everyone with that role at once: the backend checks the next request against it, and pages that are open pick it up within about a minute, without signing anyone out. Changes to roles land in the [Change Log](Change-Log) like changes to users.

## Server access

The **Server access** button in a user's row opens the list of server connections. Switch a connection on, then tick its **virtual servers** one by one: the account reaches only the ticked ones - their pages, the bot flows that run on them, the music bots whose voice port belongs to them and the live updates about them - and the server selector at the top offers only those. A connection with WebQuery needs at least one ticked virtual server before the dialog saves.

* **A virtual server added to the connection later is not covered** until you tick it here.
* **A connection without WebQuery** has no list of virtual servers to pick from, so access to it covers the whole connection (in practice its music bots).
* **Access granted before this existed** first keeps covering every virtual server of its connection. Shortly after the backend starts, and every few minutes after that, it reads each connection's list of virtual servers and turns such access into the virtual servers that exist at that moment; a connection that cannot be reached is tried again later. Until then the dialog shows all of them ticked.

Admins are never limited by this - they reach every connection and virtual server.

## Your own account

**Settings → Account**, for every role:

* **Profile Picture** (from backend 4.21.0 and frontend 4.30.0): upload, change or remove a picture of your own - PNG, JPEG or WebP, up to 1 MB, shown round and cut to its middle. It belongs to your account, not to a TeamSpeak server. It shows at the top right and wherever your account is named, for example in the user list, the change log and the connection journal; without one the usual symbol stays.
  * Everyone who can sign in may see it. The [public pages, widgets](Widgets) and the [self-service portal](Self-Service-Portal) never show it.
  * An admin can set or remove the picture of any account under **Settings → Users → Edit**.
  * If a reverse proxy of your own refuses the upload, raise its request-size limit a little above 1 MB (nginx: `client_max_body_size`, 1 MB by default).
* **Change Password:** the current password, then the new one twice (at least 6 characters).
* **Two-Factor Authentication:** a one-time code from an authenticator app (Google Authenticator, Authy and similar) on top of the password.
  1. **Enable 2FA** shows a QR code to scan — or a key to type in by hand — and asks for the 6-digit code the app then shows.
  2. After that you get **ten recovery codes**, shown **once**. Each can be used one time instead of the 6-digit code, if the authenticator app is lost. Save them somewhere safe before you close the dialog.
  3. At sign-in the code is asked for after the password. Ticking **Remember this device for 15 days** skips the code on that browser until then.
  4. **Disable 2FA** asks for your current password and removes the recovery codes and the remembered devices too.

* **Telegram:** link your Telegram account to use the [Telegram Bot](Telegram-Bot#linking-your-telegram-account), when an admin switched it on and your role may use it.

The interface language is also personal: see [Themes and Appearance](Themes-and-Appearance#language).

## Setting up Single Sign-On

Under **Settings → SSO**, point the app at any standard OpenID Connect provider:

1. **Issuer URL** — the provider's base URL. Its discovery document must be reachable at `{issuer}/.well-known/openid-configuration`; everything else is read from there, so you don't configure individual endpoints.
2. **Client ID** and **Client Secret** — from an OIDC client you register at the provider. Leave the secret blank when editing later to keep the stored one.
3. **Button label** — the text on the sign-in button (e.g. "Sign in with Keycloak").
4. **Redirect URI** — register the value the page shows, `{your-origin}/api/auth/oidc/callback`, at your provider. It must match exactly, including scheme and port. The page shows the address of the tab you are looking at, but the backend builds the address it really sends from its `FRONTEND_URL` setting, so that setting has to be your public origin too ([Configuration](Configuration#backend), [Deployment](Deployment#behind-nginx-traefik-or-caddy)).

Then enable it. A first-time SSO login always lands as a **Viewer** with no server access — promote them and assign servers manually afterwards. This is deliberate: it means simply having an account at your identity provider never grants access to a server on its own. Local username/password sign-in stays available next to it.

***
v0.22, last edited 26.12.2026
