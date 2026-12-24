# Server and Channel Groups

Two pages that manage the groups themselves — creating, deleting, membership, and moving them between servers. The *permissions* inside a group are edited on the [Permissions](Permissions) page; this is everything else.

## Server Groups

- **Members** — pick a group to see who's in it, and use the searchable client picker to **Add Member**; each member has a remove button. The picker searches your server's client database, so it finds offline clients too, not just people currently online. To change one group for many people at once, the [Client Database](Client-Database#group-mode)'s group mode does that in a table.
- **Create and delete** groups. Only real, assignable groups are shown for actions — TeamSpeak's built-in **template** groups (the ones new servers are seeded from) can't be assigned to clients and are filtered out, which is why one you expect to see may be missing; see [Tips and Pitfalls](Tips-and-Pitfalls).
- **Icons** — each group shows its actual icon, not a generic glyph.
- **Height** next to the page title sets how tall the group list and the member list are: **Automatic**, a fixed height, a value of your own, or **Fill the window** (from backend 4.17.0 and frontend 4.23.0). It is saved to your account, for this page alone. It is hidden while groups are ticked, because their buttons need the room.

### Protected groups

Every action of the web interface reaches TeamSpeak through the connection's own query login, so TeamSpeak's own "needed power" cannot protect your admins from a Moderator or Server Admin of this app. Instead, an admin can switch **Protected** on for a group (next to *Add Member* once the group is picked); a shield marks it in the list. Members of a protected group can then be kicked, banned or moved only by an admin - from the [Clients](Clients#protected-clients) page as well as from the client database. The mark belongs to that virtual server, and deleting the group removes it.

No group is protected until you mark one, so mark your admin and moderator groups before giving out those roles; the role dialog in [Users and Roles](Users-and-Roles#what-each-role-sees) warns about a connection without a protected group. A Server Admin can still change group membership, so for that role the protection is a guard against mistakes rather than a hard limit.

### Temporary memberships

A client can be put into a server group **until a deadline** - VIP for 30 days, a trial for a week. TeamSpeak itself has no expiry for a membership, so the manager keeps the deadline and takes the group away again once it has passed. It needs the same right as giving a group for good.

- **Giving a group for a limited time:** in *Add Member*, use **Temporary** instead of *Add* next to the client. The deadline is either **for** a number of minutes, hours or days, or **until** a date and time in your own time zone; the dialog shows when it ends. It can lie between one minute and five years ahead. "30 days" means 30 x 24 hours, so a change to or from daylight saving time does not move it.
- **A member who is already in the group** gets a deadline with **Set deadline** next to their name. The dialog says so plainly: the existing membership then ends with the deadline. Giving the group "for a limited time" to someone who is already a permanent member is refused, so a deadline never removes a membership by surprise.
- **The Temporary tab** lists every running deadline of the virtual server: who, which group, given when and by whom, when it ends (in your time zone) and how long is left, plus its state. Members with a deadline show it in the member list too, and the [Client Database](Client-Database) marks them with a clock.
- **Change** moves the deadline: *extend by* adds to the current end while it still lies ahead, or counts from now once it has passed (the dialog shows both dates and which one applies); *until* sets a new end, also an earlier one. **Make permanent** drops the deadline and leaves the client in the group. **Remove now** takes the group away at once.
- **When the time is up**, the group is removed within a minute - also when the backend was stopped or restarting at that moment: anything that ran out in the meantime is removed right after the next start. The removal appears in the [Change Log](Change-Log) as a change by *system*.
- **If it cannot be removed**, the entry stays open and says why, and the manager tries again with growing pauses (from 30 seconds up to 30 minutes, so TeamSpeak's flood protection is not provoked). *Waiting for connection* means the server connection is switched off or unreachable. *Error* means TeamSpeak refused, usually because the connection that gave the group lacks the power to remove members from it (`i_group_member_remove_power` against the group's needed power) - which happens when a powerful group such as an admin group is given for a limited time. Raise the power and the next try (or *Remove now*) succeeds.
- **The same connection removes it that gave it**, and before removing, the manager checks that the client's database entry still belongs to the same identity. If the client is no longer in the group (removed by hand, in the TeamSpeak client or another tool), the group or the client's database entry is gone, or the entry now belongs to someone else, nothing is removed and the entry ends as *Already removed*. Changes made outside the manager are only noticed at that moment; the list does not follow them live.
- **History:** ended entries (removed, already removed, made permanent) stay under *History* for 90 days; an admin can change that number there. Deleting a group here also deletes its deadlines.

Only server groups can be temporary; channel groups cannot.

#### Telling clients about their deadline

Clients are warned before their group ends and told when it has been taken away. Out of the box this is on, with a warning 7 days and 1 day before and short English texts. An admin changes it per virtual server under *Temporary* -> **Notifications to clients**:

- **When:** the warning times (for example `7d, 1d, 12h, 30m`, up to five), and whether the end is announced too. Each warning goes out once. A warning that had already passed when the deadline was set is skipped (a three-day deadline gets no "seven days left" warning); after downtime only the closest one is sent. Changing a deadline starts its warnings over. *Make permanent* and *Remove now* send nothing.
- **How:** a client who is online gets a **private message**, and a **poke** if you switch that on (pokes are cut to 100 characters). A client who is offline gets an **offline message** at once - TeamSpeak does not point it out when they connect, it just sits in their inbox - and the private message/poke as soon as they are online again: a warning until the deadline, the end notice for up to 30 days.
- **What:** one text for warnings, one for the end. The manager does not know a client's language, so write them in the one your users read. Placeholders: `{client}` (nickname), `{group}`, `{expires}` (date and time in the time zone you set, written with the zone name, e.g. `2026-11-07 10:00 Europe/Berlin`), `{days}` and `{hours}` left. The form shows a preview.

The messages come from the server connection's query login, so its nickname is the sender the client sees. Under the state of each entry the list shows the last notice: what, when, which ways it went out, and whether something is still waiting for the client - including TeamSpeak's reason if a way failed.

## Channel Groups

Everything above, plus a second view:

- **By Client** — instead of "who is in this group", this asks "where does this client hold a non-default channel group". Pick a client and you see every channel where they have one, and can change it per channel or for several channels at once — the quick way to audit or adjust one person's standing across the whole tree.

## Bulk selection

Both pages let you tick several groups with checkboxes and **delete them in one step**, rather than one at a time. If some cannot be deleted, a window lists them with the reason. Before a group is deleted - one or several - the manager takes a backup with a snapshot of the virtual server ([Backups](Backups#before-a-deletion)). For admins the "deleted" notice offers **Bring back from the backup**: it opens the snapshot comparison with that backup and the deleted groups already ticked, so they can be [brought back on their own](Server-Maintenance#restoring-single-groups-and-channels), with new IDs.

## Export and import between servers

Select groups and **export** them to a JSON file holding each group's name and full permission set. **Import** reads that file back onto the current server — the detail of merging into the current selection versus replacing it, and why exports deliberately contain permissions but **not** membership, is covered in [Permissions → Exporting and importing groups](Permissions#exporting-and-importing-groups). Import always creates **new** groups; it never overwrites an existing one, even on a name collision.

***
v1.8, last edited 24.12.2026
