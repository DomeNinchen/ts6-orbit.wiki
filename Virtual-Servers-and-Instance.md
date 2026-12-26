# Virtual Servers and Instance

One TeamSpeak installation — the **instance** — can run several **virtual servers**, each with its own port, channels, groups and clients. Three pages deal with that structure: **Virtual Servers** (*Overview*) lists, starts, stops, creates and deletes them, **Instance** (*System*) shows and edits what is shared by all of them - both for admins only - and **Advanced Settings** (*System*) edits the settings of the one virtual server you have selected, which server admins may do as well. The routine whole-server operations — a global message, snapshots, resetting permissions — are on [Server Maintenance](Server-Maintenance).

Some installations run only one virtual server — a licence can limit it to one — and the pages then simply show that one.

## Virtual Servers

The page opens with four counters — **Servers** (online + offline), **Autostarting**, **Slots** (all virtual servers together) and **Autostart Slots** — and one card per virtual server:

* the name, an **ONLINE** or **OFFLINE** badge, its **SID** (the virtual server ID that appears in the Query Console's `use sid=…`), its port and, while it runs, the **users / slots** and the uptime. Users are all connected clients without the ServerQuery connections, the same figure as on the [Dashboard](Dashboard#history-over-days-and-weeks);
* **Select** makes it the virtual server the rest of the app works on (the Dashboard, Channels, Clients and so on follow it); **Deselect** lets go again. The selected one is marked. The selection is also in the header.
* **Start** and **Stop**. **Stop does not ask for confirmation** and disconnects everybody on that virtual server.
* **Delete**, see [below](#deleting-a-virtual-server).

**Create Server** asks for a name, the number of slots (32 by default), optionally a port (empty means the first free one) and whether it should start together with the instance.

### All servers on this page

With **All servers** in the server selector (from frontend 4.28.0) the page shows every connection below the other, each with its name, its own counters, its virtual servers and its own **Create Server** button.

* **An action only affects the connection it belongs to.** The dialogs for creating and deleting name that connection. **Stop** does not ask here either.
* **Select** makes a virtual server the one the rest of the app works on. This page stays on **All servers** and marks it.
* **A click on a connection's name** opens that connection alone.
* A connection without an API key has no virtual servers to show and says so. One that cannot be reached or is disabled shows the reason.

### Deleting a virtual server

**Delete** works only on a **stopped** virtual server; on a running one the button is greyed out and says to stop it first. So deleting is always two steps: **Stop** (which disconnects everybody), then **Delete**.

The dialog says what goes with the server: its channels and their files, server and channel groups, permissions, the client database, bans, icons and tokens. It cannot be undone. To confirm, type the server's name. When it is the instance's first server (SID 1) or the last one left, the dialog warns about that too; without any virtual server nobody can connect until a new one is created.

**Backup first.** Before deleting, the manager takes a backup: its database plus a snapshot of that virtual server, listed on the [Backups](Backups#before-a-deletion) page as *Before deletion*. If the backup fails, nothing is deleted; the dialog shows why and offers **Delete without a backup**. The snapshot brings back only part of the server — groups, channels and client profiles, but no bans, icons or channel files. To use it, create a new virtual server and put the snapshot back there ([Server Maintenance](Server-Maintenance#snapshots)).

**The manager's own data for that server** is tidied up right after the deletion, and the dialog lists what was done:

* removed: users' access to this virtual server ([Users and Roles](Users-and-Roles)), protected groups, raid protection settings and the notice settings of temporary groups;
* ended: open temporary group memberships (they stay in the list as history);
* switched off: its support queues and its bot flows, so they do not fail on every run;
* left as they are: embed widgets that show this server — the dialog names them, edit or delete them yourself;
* kept until their retention ends: change log, statistics, connection journal, raid incidents and support cases.

Good to know:

* TeamSpeak never hands out the SID of a deleted server again; a new server always gets a new number.
* The port is free again right away and can be given to a new server.
* A stopped server can show up as **ONLINE VIRTUAL**: TeamSpeak keeps it open in the background because a query connection (such as the manager's own statistics) asked it something. It has no clients and counts as stopped; **Delete** works on it.
* If the server was started again or deleted elsewhere while the dialog was open, the page says so and refreshes the list. If the manager's query account lacks the TeamSpeak right to delete virtual servers, the page names that right.
* Only admins can delete a virtual server. The [Query Console](Query-Console) can still do it too (`serverdelete`, which it treats as dangerous).

The Autostart Slots figure is left as "—" when TeamSpeak does not report the slots of a stopped autostart server, because a partial sum would be wrong.

## Instance

The **Instance** page is the view from above:

| Card | Shows |
|---|---|
| **Version** | TeamSpeak's version, build and platform. |
| **Host** | The instance's uptime, the bytes sent and received since it started, the running virtual servers against all created ones (TeamSpeak reports no maximum number of virtual servers), and under **User Slots** the clients online against the slots of all virtual servers. |
| **Database** | The database plugin's version, the file-transfer port and the permissions version. |
| **IP Bindings** | The addresses the instance listens on for voice, query and file transfer. |

**Instance Settings** edits nine numbers; **Save Changes** writes only the ones you touched (a field you empty is left out, not cleared), and it does not ask; it stays disabled until a field holds a new number. They affect **every** virtual server:

* **Guest ServerQuery Group** and the four **Template … Group** fields — which groups TeamSpeak uses as the blueprint when it creates a new virtual server, and as the guest group of ServerQuery logins.
* **File Transfer Port** — the port that file transfers use. If you change it, the new port has to be open to the manager's backend too, or the [Files](Files#what-it-needs) page stops transferring.
* **Flood Commands**, **Flood Time (sec)** and **Flood Ban Time (sec)** — the query flood limit: how many commands an address may send within that time before TeamSpeak bans it for the ban time. Every request the manager makes comes from the same address, so a limit that is too low can lock the whole app out; the [Query Console](Query-Console#flood-protection) keeps to half of it.

## Advanced Settings

**Advanced Settings** edits the virtual server selected in the header, in four tabs. **Every card has a Save button of its own** and saves only the fields on that card. The values are read when the page opens; if someone changes them elsewhere meanwhile, reopen the page before you save.

### Appearance

* **Welcome & Host Message:** the *Welcome Message* shown to clients right after they connect; the *Host Message* and its mode — don't show, show in the chat log, show as a modal, or show as a modal and then quit.
* **Host Banner:** a link URL, an image URL, the interval in seconds after which clients fetch the image again (the page calls it the rotation interval) and the display mode (no adjust, stretch ignoring the aspect ratio, keep the aspect ratio).
* **Host Button:** the link opened on a click, an image URL and a tooltip.

### Access & Groups

* **Default Groups:** the default server group, the default channel group and the default channel admin group, chosen from the server's groups (with their icons). The default server group is the one every new client lands in; the default channel group is the one TeamSpeak does not record as an assignment (see [Tips and Pitfalls](Tips-and-Pitfalls#permissions)).
* **Access & Security:** the **server password** (leave it empty to keep the current one — the field cannot remove a password), the minimum identity security level a client needs to connect, the minimum desktop client version (*Minimum Client Build*), the **reserved slots**, **Codec Encryption** (per-channel setting, forced off or forced on) and whether the server is **shown on the global weblist**.

### Moderation & Logging

* **Complaints:** how many complaints get a client banned automatically, for how long (seconds), and after how long a complaint is forgotten. See [Moderation](Moderation#complaints).
* **Priority & Silence:** how many clients must be in a channel before forced silence applies, and by how many dB a priority speaker lowers the others.
* **Anti-Flood:** the points a client loses per tick for behaving, and the points at which TeamSpeak blocks its commands and, further up, its connections. These are the limits behind the flood protection that throttles a client's commands and refuses too many new connections from one address; for music bots see [Music Bots](Music-Bots#flood-protection-on-the-teamspeak-server).
* **Event Logging:** six switches for what TeamSpeak writes into the [server log](Server-Logs): clients, ServerQuery clients, channels, permissions, server changes and file transfers. With *Clients* off the log shows no connects and disconnects.

### File Transfer Limits

Per user: an upload quota and a download quota in MB, and an upload and download bandwidth in bytes per second. `0` means unlimited.

***
v0.7, last edited 26.12.2026
