# Server and Channel Groups

Two pages that manage the groups themselves — creating, deleting, membership, and moving them between servers. The *permissions* inside a group are edited on the [Permissions](Permissions) page; this is everything else.

## Server Groups

- **Members** — pick a group to see who's in it, and use the searchable client picker to **Add Member**; each member has a remove button. The picker searches your server's client database, so it finds offline clients too, not just people currently online. To change one group for many people at once, the [Client Database](Client-Database#group-mode)'s group mode does that in a table.
- **Create and delete** groups. Only real, assignable groups are shown for actions — TeamSpeak's built-in **template** groups (the ones new servers are seeded from) can't be assigned to clients and are filtered out, which is why one you expect to see may be missing; see [Tips and Pitfalls](Tips-and-Pitfalls).
- **Icons** — each group shows its actual icon, not a generic glyph.

### Protected groups

Every action of the web interface reaches TeamSpeak through the connection's own query login, so TeamSpeak's own "needed power" cannot protect your admins from a Moderator or Server Admin of this app. Instead, an admin can switch **Protected** on for a group (next to *Add Member* once the group is picked); a shield marks it in the list. Members of a protected group can then be kicked, banned or moved only by an admin - from the [Clients](Clients#protected-clients) page as well as from the client database. The mark belongs to that virtual server, and deleting the group removes it.

No group is protected until you mark one, so mark your admin and moderator groups before giving out those roles; the role dialog in [Users and Roles](Users-and-Roles#what-each-role-sees) warns about a connection without a protected group. A Server Admin can still change group membership, so for that role the protection is a guard against mistakes rather than a hard limit.

## Channel Groups

Everything above, plus a second view:

- **By Client** — instead of "who is in this group", this asks "where does this client hold a non-default channel group". Pick a client and you see every channel where they have one, and can change it per channel or for several channels at once — the quick way to audit or adjust one person's standing across the whole tree.

## Bulk selection

Both pages let you tick several groups with checkboxes and **delete them in one step**, rather than one at a time. If some cannot be deleted, a window lists them with the reason. Before a group is deleted - one or several - the manager takes a backup with a snapshot of the virtual server ([Backups](Backups#before-a-deletion)).

## Export and import between servers

Select groups and **export** them to a JSON file holding each group's name and full permission set. **Import** reads that file back onto the current server — the detail of merging into the current selection versus replacing it, and why exports deliberately contain permissions but **not** membership, is covered in [Permissions → Exporting and importing groups](Permissions#exporting-and-importing-groups). Import always creates **new** groups; it never overwrites an existing one, even on a name collision.

***
v1.4, last edited 31.10.2026
