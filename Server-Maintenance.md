# Server Maintenance

This is the **Miscellaneous** page in the navigation — a few whole-server operations that don't belong to any one feature. Some are routine, one section can wipe your permission setup, so it's worth knowing what each does. Starting, stopping and creating virtual servers, and the instance-wide and per-server settings, are on [Virtual Servers and Instance](Virtual-Servers-and-Instance).

## Global message

Send a message to everyone on the virtual server at once — the server-wide announcement, not a channel or private message. Type it and send; there's nothing to undo, so it's a one-shot broadcast.

## Identity

Sets the **nickname the manager's own query connection** shows under on the server. It's cosmetic — it changes how this app appears in the client list and the server log, not what it can do. Give it a recognisable name so admin actions in the log are obviously "the manager" and not a mystery client. (This is separate from a bot flow's [Bot Identity](Bot-Flows#bot-identity), which is a distinct login.)

## Snapshots

A **snapshot** is TeamSpeak's own full export of a virtual server — channels, groups, permissions, the lot — as a single file.

- **Create** produces the snapshot and downloads it to your machine as a dated `.json` file. Keep it somewhere safe; this is a genuine backup of the server's structure. It also holds the server's known client identities, so treat it as private. Files, icons and avatars are not in it.
- **Restore** takes a snapshot file back and deploys it onto the selected virtual server. The files from the [Backups](Backups#teamspeak-snapshots) page's TeamSpeak snapshots work here as they are.

Restoring is a heavy operation that reshapes the target server to match the file, so it asks for the virtual server's **name typed in** before it runs. Before you confirm, know what it does:

- Channels, groups, permissions and settings become those in the file. Take a fresh snapshot of the current state first so you can get back.
- **Every channel gets a new ID.** Anything in this app that stores a channel ID - bot flows, a music bot's default channel - has to be adjusted afterwards.
- **Files in the channels are dropped** unless **Keep the files in the channels** stays ticked (it is by default); with it they move to the restored channels.
- **TeamSpeak does not check permissions while restoring**, so a snapshot can hand out permissions nobody would otherwise have. Only restore snapshots from a source you trust. Note this is the *TeamSpeak server's* structure; it is not the same as backing up **this app's** own data, which the [Backups](Backups) page does (and the `data/` volume covered in [Deployment](Deployment#what-to-back-up)).

### Comparing a snapshot with the server

**Compare with server** opens the snapshot comparison (admins only); **Compare** next to a backup on the [Backups](Backups#teamspeak-snapshots) page opens it with that backup already chosen. It shows what differs between two states of the virtual server and changes nothing - a good look before restoring anything.

- **Before and after:** each side is a [backup](Backups#teamspeak-snapshots) that holds a snapshot of this virtual server or a snapshot file like the ones **Create** downloads; the after side can also be the server as it is now (the default). So you can compare a backup with the server, or two backups (or a file and a backup) with each other. Snapshots protected with a password cannot be compared.
- **What is compared:** server groups, channel groups and channels, each with its permissions. Every object that differs is listed as **new** (only on the after side), **removed** (only on the before side) or **changed**, with the fields and permissions side by side under the names of the two sides. A permission shows its value and whether it is negated or skipped. For channels this includes the parent channel and the position (the channel it is sorted below).
- **Matched by ID:** a group that was deleted and created again under the same name is a different group to TeamSpeak, so it shows up as removed *and* new. After a full restore every channel has a new ID, so an older snapshot then shows all channels as removed and new.
- **Not compared:** server settings, client permissions and memberships. Server keys, password hashes and client identities in the snapshot are never shown.
- The current state is read as a fresh snapshot for the comparison and is not stored. A comparison does not appear in the [Change Log](Change-Log).
- Search (name, ID or permission), a filter by kind and pages keep a long list readable.

### Restoring single groups and channels

When the before side is a backup or a snapshot file and the after side is the current server, every server group, channel group or channel that is **only in the snapshot** (deleted since) can be ticked and brought back with **Restore selected** - without putting the whole snapshot back.

- **Preview first.** It lists each object with its number of permissions (and members for server groups), and changes nothing. If the name is already taken (for a channel: under the same parent), you choose per object: skip it, or create it under another name (at most 30 characters for a group, 40 for a channel). Optionally the server group members are added again - only clients that are still in the client database.
- **Channels go back to their place.** A channel is created under its old parent and below the same channel as before, with its topic, description, limits, codec and permissions. If its parent was deleted too, the parent comes along automatically; the channel's deleted subchannels are offered and ticked, and you can leave any of them out. A channel that had a **password** cannot get the old one back - TeamSpeak keeps only a hash of it - so the preview asks for a new password; leave it empty and the channel comes back without one. A former default channel does not become the default again. Files that were in a channel are not part of a snapshot.
- **A backup first.** Before anything is created, a backup of this virtual server is taken automatically (the same kind as [before a deletion](Backups#before-a-deletion)). If it fails, nothing is restored and the dialog offers to restore without a backup.
- **New objects with new IDs.** Groups and channels are created with the manager's own TeamSpeak rights, like any made on the Server Groups or Channels page - unlike a full snapshot restore, TeamSpeak checks permissions here. A permission the manager may not set is reported, and the object is kept.
- **The result** shows per object the old and the new ID, which permissions could not be set, whether a channel got a new password, what was skipped and why, and every place in the manager that still names the old ID: protected groups, running temporary groups, support queues, raid protection, chat command rights, a music bot's default channel and bot flows. Those are **not** changed - switch them to the new ID where you want them. Bring the same object back twice and the second time it is skipped (its name is taken).
- Each restore is one entry in the [Change Log](Change-Log) with a line per object.

### Setting single permissions and fields back

For a group or channel that still exists but has changed since the snapshot (again: before = a backup or snapshot file, after = the current server), each changed row can be ticked: names, channel fields such as topic, description, limits and codec, and permissions. **Set selected back** gives them the value they have in the snapshot; a permission the snapshot's object did not have is removed.

- A preview lists each row with the value it will get, and changes nothing. A backup of the virtual server is taken first, as above.
- Not possible this way: the place in the channel tree (move the channel instead), a channel password (only a hash of it is in the snapshot) and the default channel.
- It runs with the manager's own TeamSpeak rights; the result shows one line per row - set, skipped and why, or TeamSpeak's error - and the run is one entry in the [Change Log](Change-Log).

## Danger Zone

**Reset all permissions** returns the virtual server's permissions to TeamSpeak's defaults. It asks for confirmation because it is exactly as destructive as it sounds — every custom permission you've set across every group and channel is gone. Take a snapshot first. There is no undo beyond restoring one.

***
v0.9, last edited 15.11.2026
