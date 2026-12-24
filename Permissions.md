# Permissions

TeamSpeak's permission system is the part that costs administrators the most time. This page explains the model first, then the tools this app gives you for working with it.

## The five layers

A permission can be granted in five different places. TeamSpeak calls them tiers:

| Tier | Layer | What it is |
|---|---|---|
| 1 | **Server Group** | A group a client belongs to. Applies everywhere on the server. A client can be in several at once |
| 2 | **Client** | Set directly on one specific client, server-wide |
| 3 | **Channel** | A property of the channel itself — e.g. the talk power needed to speak in it, or its icon (`i_icon_id`, which the Edit Channel dialog sets — see [Channels](Channels#channel-icons)) |
| 4 | **Channel Group** | A group a client holds *within one channel*. Every client is in exactly one per channel |
| 5 | **Client in Channel** | One client, in one specific channel. The narrowest possible scope |

If a permission isn't set on any layer, it counts as zero or false.

## Which layer wins

**A higher tier overwrites a lower one.** In order:

> Server Group → Client → Channel → Channel Group → Client in Channel

This surprises people, so it is worth stating plainly: **a channel group beats a permission set directly on the client.** Being "personally" granted something does not make it win.

> This is documented in `doc/server/permissiondoc.txt`, which ships with the TeamSpeak server itself — worth reading in full if you administer permissions regularly. Explanations found elsewhere online sometimes state a different order, so prefer that file.

### Several groups, same permission

Within a single tier — a client in three server groups, all granting `i_client_kick_power` — the **highest value wins**.

### The negate flag

Negate exists to build groups that take something *away*. If any entry for that permission carries the negate flag, the result within that tier is the **lowest negated value** instead of the highest.

The classic use is a "Sticky" group containing only `i_channel_join_power = -1` with negate set. Anyone put in it can no longer switch channels, even if another of their groups grants a positive value.

### The skip flag

Skip protects a permission from being overridden by the channel layers. Set on a **Server Group (1)** or **Client (2)** permission, it means that permission *"will not be altered by any overlapping permission in the Channel Groups (Tier 4) or the Channel (Tier 3) layer"*.

This is how an admin group stays immune to channel groups: without skip, any channel group could quietly restrict your administrators inside a channel.

Note that skip does **not** protect against Tier 5 (Client in Channel) — the documentation names only tiers 3 and 4.

## The Permissions page

Five tabs correspond to the five layers above, plus three tools that work across all of them. Admins get a third one, [Automatic Groups](#automatic-groups), which works differently from everything else on the page.

**Height** next to the page title sets how tall its lists are, in every mode except **Why?**: **Automatic**, a fixed height, a value of your own, or **Fill the window** (from backend 4.17.0 and frontend 4.23.0). It is saved to your account, for this page alone. It is hidden while there are unsaved changes, because their buttons need the room.

### Editing one entity

Pick a layer, pick an entity on the left, edit its permissions on the right. Permissions are grouped into categories; use the search box to narrow down.

* **Only show set** hides everything this entity doesn't explicitly define — usually what you want, since the full list is around 500 entries.
* **Advanced / Simple** switches what each row is labelled with. *Advanced* shows the raw name (`b_virtualserver_create`), *Simple* shows TeamSpeak's own plain-language description ("Create virtual servers"). Whichever isn't shown appears on hover. This applies everywhere, including the dialogs.

The **Client in Channel** tab works differently from the others by necessity: TeamSpeak has no command to list every channel-client override that exists on a server, so there is nothing to browse. Pick a channel, then add the clients you want to work on.

### Bulk Apply

Select several entities with the checkboxes, and you get Bulk Apply: set a value once and push it to all of them. Each row shows what the selection holds — the value they all share, **mixed** where they differ or only some have it (hover to see each one's own value), or the usual empty field where none has it. For every entity side by side, use [Compare](#compare) instead.

* **Removing a permission from all of them:** empty a shared value, untick a granted boolean, or use the row's remove button. A mixed row is removed with the remove button only — typing a value into it and deleting it again just takes the typing back.
* **Booleans** are three-state: granted, not set, or a dash for mixed. Clicking a mixed one grants it to every selected entity.
* **Only show set** works here too and lists what at least one of the selected entities has.
* Nothing is written until you press **Apply to N**.

### Compare

With several entities selected, switch to Compare to see them side by side, one column each, and edit any single cell independently.

* **With three or fewer entities**, every row colours itself automatically: **red** is the highest value in that row, **green** the lowest, **yellow** a tie or the middle value, **pink** means not set. No clicking required.
* **With more than three**, that ranking stops making sense, so it falls back to a reference-based scheme: click any cell to pin it, and the rest of that row colours relative to it.
* **Add/Remove Perm** controls which permissions are listed. Everything is shown by default; untick what you don't care about. It is organised into category tabs with a select-all per tab.
* **Add Target** loads a previously exported group file as an extra, read-only column — useful for comparing a live group against a saved reference or against a group from another server.
* **Only show differing** hides every row where all columns agree.

### Find Permission

The reverse lookup: *"where is this permission actually set?"*

Pick a permission and get every place it is assigned across all five layers, with the entity's real name and the value. Clicking a result opens it in the editor.

Useful when you know something is granting an ability but not where it comes from.

### Permission Overview

Pick a client **and** a channel, and see every permission that applies to them there, with the layer each one comes from.

Where several layers grant the same permission, the winning one is highlighted and the losing sources stay listed, struck through with their values. That is deliberate: TeamSpeak reports every contributing layer but never tells you which one it actually used, and there is no command that reveals the effective value for another client. The winner is therefore calculated here, following the tier rules above — so the raw sources stay visible for you to check.

### Why?

Answers one concrete question: *can this client do this to that client?* Pick who acts, the action and the target; both can be online or only in the client database.

Actions: kick from the server or from the channel, ban (with a duration), move (with a destination channel), poke, send a private message, add to or remove from a server group.

The answer is **Allowed**, **Denied** or **Not possible** (for example kicking someone who is offline, or adding someone to a group they are already in). Below it, every check TeamSpeak makes for that action is listed with both numbers — the power of the one who acts and the power the target asks for — the channel each value was read in, and the entry that sets it: which server group, which channel group in which channel, a client permission and so on. Click an entry to open it in the editor. A failed check comes with a suggestion of what to raise and where; nothing is changed from here, the editor stays the place to do that.

What the check follows, all measured on a TeamSpeak 6 server:

* **Equal is enough.** An action passes when the power is at least the needed power; a value that is not set counts as 0.
* **The channel matters.** Kicking, banning, poking or messaging a connected client reads the power of the one who acts *in the target's channel*, so a channel group or channel permission elsewhere does not help. Moving needs the power in the target's channel *and* in the destination. Server group changes and banning someone who is offline read it in the acting client's own channel.
* **Group changes need a second power.** Adding or removing a group member also compares the client permission modify power with what the target asks for.
* **Bans have a time limit.** The maximum ban time must cover the duration you picked; a permanent ban needs it set to -1. Banning someone who is offline needs the permission to create bans instead of the ban power.
* **Not judged:** whether the one who acts may also join the destination channel of a move (join power, permanent or temporary channel rights). TeamSpeak checks that too; the answer reminds you of it.
* **Offline actor:** someone who is not connected is checked for the server's default channel, where a new connection usually starts. Values that only apply in another channel are not included, and the answer says so.

**Several actors at once.** Tick **Compare several actors** to pick up to ten clients who act, against one target and one action. The answer becomes a table with one row per actor (with planned changes: now and planned), rows whose answer changes are highlighted, and **Reasons** opens the usual single answer for that actor. Planned changes for the one who acts apply to each actor in turn. Each actor is checked on its own, so ten actors cost about ten times the TeamSpeak queries of a single check.

**Keeping an answer.** Above every answer, **Copy as text** puts it on the clipboard in your language (with the planned changes and every check), and **Download JSON** saves it as a file with the question, the planned changes and the full answer per actor. Both are made in the browser from the answer already shown; nothing is asked again.

This is about permissions *inside TeamSpeak*. Whether a user of this web interface may kick or ban through it is a separate matter: see [Users and Roles](Users-and-Roles). Anyone who can open the Permission Overview can use this tab.

#### What if

The same question can be asked for a planned change before it is saved. Below the pickers of the Why? tab, the **What if** section collects planned changes in a list; the check button then compares instead of checking. The answer is shown twice, **Now** and **With the planned changes**, side by side with every check, together with a line saying whether the answer changes and which server groups each client ends up in. Nothing is changed on the server, and the preview leaves no entry in the change log. The planned side gives no fix suggestion, since it is not the state of the server; its entries still open the group in the editor. Unsaved edits of one entry in the editor (a server group, a client, a channel group, a channel or a client in a channel) can be taken over directly: next to **Save**, **Why? with these changes** opens the tab with them as planned changes. For a client or a client in a channel there are two buttons instead, **Why? as the one who acts** and **Why? as the target**; it is then preselected in that role. The edits stay unsaved in the editor. The same comparison is available through the API (`explain-whatif` next to `explain` under the virtual server's permissions), with the same access as Why?.

What can be planned, up to 20 changes at once:

* **Server group membership** of the one who acts or of the target: add to a group or remove from one. As in TeamSpeak, a client without any group is in the server's default group; adding the first group takes it out of there, removing the last one puts it back. When the client has a [temporary membership](Server-and-Channel-Groups#temporary-memberships) in the group being removed, the list says until when; the comparison itself does not depend on it.
* **A server group's value** of a permission: set, change or remove it. It counts for whoever is a member after the planned changes, the one who acts and the target alike.
* **A client's own value** of a permission (client permissions): set, change or remove it.
* **A client's channel group in a channel**: a client has exactly one channel group per channel, so giving it another one replaces the old one there; giving it the server's default channel group means "no own channel group" again.
* **A channel group's value**, **a channel's value** and **a client's value in a channel** (Client in Channel): set, change or remove it. A channel group value counts in every channel where the one who acts or the target has that group after the planned changes.

Channel changes only matter in the channels the answer reads: the target's channel for kicking, banning, poking or messaging someone who is online, the target's channel and the destination for a move, the acting client's own channel for server group changes and offline bans. A planned change in any other channel cannot change the answer; the result says so. Changes that cannot happen (adding a client to a group it is already in, to the default group or to a template or query group, giving a channel group it already has there, the same entry changed twice) are refused with a reason instead of being guessed.

### Automatic Groups

**Admins only.** This is the one mode that does not edit a single entity: it adds permissions to, or removes them from, a whole kind of server group at once, on every virtual server of the TeamSpeak instance. It is TeamSpeak's own `servergroupautoaddperm` and `servergroupautodelperm`.

TeamSpeak finds the groups by a number kept in each group's `i_group_auto_update_type` permission:

| Type | Name |
|---|---|
| 10 | Channel Guest |
| 15 | Server Guest |
| 20 | Query Guest |
| 25 | Channel Voice |
| 30 | Server Normal |
| 35 | Channel Operator |
| 40 | Channel Admin |
| 45 | Server Admin |
| 50 | Query Admin |

1. Open **Permissions** and choose **Automatic Groups**, the last button in the row after *Permission Overview*. Other roles don't see it.
2. Pick **Add Permissions** or **Remove Permissions**, then the **group type**.
3. Tick the permissions on the left. For *Add*, each one gets its value on the right: a box for a `b_` permission (on by default), a number for any other, which stays empty until you type one. [Skip](#the-skip-flag) and [Negate](#the-negate-flag) are ticked per permission.
4. Press the button at the bottom. A confirmation window names the action, the type, the permissions and the scope, and nothing is sent until you accept it.

What to know before you do:

* **Every virtual server, not just the one you are looking at.** The change reaches the matching groups on all virtual servers of the instance, not only the one selected in the sidebar. Groups that already exist change straight away.
* **Regular groups only.** The match is on the permission's value, as TeamSpeak's own documentation for the command puts it, and only regular server groups (the kind you can put clients in) are changed. The template groups (see [Tips and Pitfalls](Tips-and-Pitfalls#permissions)) and the two built-in *Server Query* groups carry the same permission but were left alone when this was tried on a TeamSpeak 6 server (6.0.0-beta13.1), so *Query Guest* changed nothing there. A group you made yourself is included only if it carries the permission with that value.
* **Add overwrites.** A group that already has the permission gets the new value, Skip and Negate in place of the old ones. **Remove** takes the permission away from those groups completely.
* **There is no undo.** Neither command remembers what was there before. [Export the groups](#exporting-and-importing-groups) first: Compare's *Add Target* can then show you the original next to the live group.
* **The query login needs a permission for it.** TeamSpeak asks for `b_permission_modify_power_ignore` on both commands. The default `serveradmin` query login has it; with a more restricted login TeamSpeak refuses, and the page shows its message.

To see which groups would take part before you press anything, use [Find Permission](#find-permission) on `i_group_auto_update_type`: it lists the regular server groups that carry it, with the number each holds. It lists channel groups too, which these two commands don't touch.

## Exporting and importing groups

On the Server Groups and Channel Groups pages you can select groups with checkboxes and export them to a JSON file containing each group's name and full permission set. Import reads that file back and creates **new** groups — it never overwrites an existing group, even on a name collision.

Deliberately, exports contain permissions only, not membership: the clients on a target server are usually different people entirely.

***
v0.15, last edited 24.12.2026
