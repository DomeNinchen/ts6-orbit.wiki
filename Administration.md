# Administration

The installation-wide admin tasks that don't belong to any one server, all under **Settings**.

## Scheduled restarts

**Settings → Restart** lets you schedule the backend to restart on a recurring basis. A periodic restart is a cheap way to keep a long-running deployment healthy — it clears any accumulated state and reconnects everything cleanly. Because the container runs node as PID 1 and shuts down cleanly on signal, a restart disconnects the query session and music bots properly and they reconnect on their own right after (this is the fix described in the [Changelog](https://github.com/DomeNinchen/ts6forkmanager/blob/main/CHANGELOG.md) under Reliability).

## Update status

**Settings → Update Status** compares your running **backend**, **frontend** and **sidecar** against the latest on each component's `main` branch and shows, per component, the current and latest version and whether an update is available. The three are versioned independently, so it's normal for one to have an update while the others don't. Actually applying an update is a deployment step, covered in [Deployment → Updating](Deployment#updating).

## Users and sessions

User accounts, roles, per-server access and active-session revocation are on the [Users and Roles](Users-and-Roles) page.

## Runtime debug toggles

**Settings → Debug** has logging switches that take effect immediately, no restart or environment variable needed — ServerQuery, Voice Bot and Rank Check logging. What they're for and how to read the output is in [Troubleshooting](Troubleshooting#when-something-silently-does-nothing).

## yt-dlp cookies

Age-restricted and members-only video needs YouTube cookies, managed under **Settings → YouTube** — see [Music Bots](Music-Bots#age-restricted-and-members-only-content).

## Storage notice

**Settings → WebGui** has a switch for the small notice about what the interface keeps in the browser. It is on by default, applies to everyone including the login page, and is purely informational. What it says, what it is not, and what your own hosting adds are on [Privacy and Hosting](Privacy-and-Hosting#the-storage-notice).

***
v0.2, last edited 05.10.2026
