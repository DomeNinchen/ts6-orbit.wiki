# Channels

The **Channels** page shows the channel tree of the selected virtual server, with the clients sitting in each channel, and is where channels are created, copied, edited, moved and deleted. Everyone with access to the server can look at it; changing anything needs the Server Admin or Admin role — see [Users and Roles](Users-and-Roles).

## The tree

- Channels are nested the way TeamSpeak has them. On the right each one shows its **ID** (`#12`), a lock if it has a password, and how many clients are in it. Each of these has its own column, so they line up over the whole tree. The header counts the channels and the clients online.
- The clients in a channel are listed under it, each with a status icon and its server group icons - see [Clients in the tree](#clients-in-the-tree) below.
- **Height** in the tree's header sets how tall the tree is: a fixed height (600 px unless you change it, or a value of your own from 200 to 2000 px), **Automatic** (the whole tree, the page scrolls) or **Fill the window** (down to the bottom of the window, scrolling inside). It follows your account, like the same setting of some [dashboard tiles](Dashboard#height-of-a-tile) and of the pages Files, Icons, Permissions and Server Groups.
- **Drag a channel onto another one to move it below that one.** (Server Admin and Admin.)
- For admins, three small buttons sit at the end of a row: copy, edit and delete. With a mouse they appear when you point at the row or reach them with the keyboard; on a touch screen they are always shown. The delete button needs the **channels.delete** right.

## Clients in the tree

- **Status icon** in front of the name: active, **away** (pointing at it shows the away message) or **idle**. Small extra icons follow the name for a muted microphone, muted speakers and a client that is recording. Query connections (this app's own among them) keep a terminal icon and a **Query** badge. Every icon explains itself when you point at it.
- **When a client counts as idle** is your own setting: **Idle after** in the tree's header (default 5 minutes). It follows your account, so other users keep theirs, and it also applies to the dashboard's [Online by group](Dashboard#online-by-group) tile. It goes by TeamSpeak's own idle time, which only knows that the client has not done anything - it is not a measure of whether the person is there.
- **Recording** is what the client itself reports to TeamSpeak. A recorder outside the TeamSpeak client (screen or audio capture) is not visible.
- **Server group icons** stand on the right, just before the channel IDs (on a phone at the end of the row), in the order the server sorts its groups. Groups without an icon show nothing, and so do the TeamSpeak client's built-in icons (they are not files on the server). At most five are shown; the rest fold into **+N**, which lists all of them when you point at it or reach it with the keyboard.
- Group icons need the right to see the server group list (**groups.view**); without it the tree shows the status icons only. Each icon is fetched once per page visit no matter how many clients share it.

## Client card and menu

- **Point at a client's name** for a moment, **tap** it on a phone, or reach it with the keyboard and press Enter: a card opens with the client's unique ID (with a copy button), database ID, channel, TeamSpeak version, operating system, server groups and away/idle state. Admins also see the IP address; roles allowed to read the client database also see a few profile figures and a **Full profile** button that opens the same profile as the [Client Database](Client-Database) page.
- **Right-click a client** for the same actions as a menu. Right-clicking a channel, dragging channels and selecting several stay as they were.
- **Actions**: private message, poke, move to another channel, server groups (tick or untick several at once; each change is reported on its own), kick and ban. The kick, ban and move dialogs are the ones from the [Clients](Clients) page, so protected server groups are respected there too and a refused client is named with the reason.
- **Only what your role allows** is offered - an action you have no right to does not appear. A role that may only send messages sees just message and poke.
- **Query connections** only offer info and move: a message or poke would reach no one, and kicking a service only drops a connection that comes back.
- The tree refreshes after each action.

## Creating and copying

- **Create Channel** takes one name per line and makes a **permanent** channel for each, at the top level of the tree. Several lines create several channels at once; if some fail, a window shows how many were created and lists each failed name with TeamSpeak's reason. Besides the name, the dialog can set [extra channel permissions](#extra-channel-permissions) on every new channel; everything else is set afterwards by editing the channel.
- **Use as template** (the copy button on a row) makes a new channel under the same parent, with the name you give it and the original's topic, description, codec and codec quality, client limits, channel type and needed talk power. The password, the icon and any permissions set on the channel are **not** copied.

## Editing one channel

The pencil on a row, or **Edit Selected** with exactly one channel ticked, opens a dialog with four tabs. It loads the channel's settings fresh from the server every time it opens, so what you see is what the server has.

| Tab | What's in it |
|---|---|
| **General** | Name, **icon**, topic, description and password (leave the password empty to keep the current one) |
| **Voice** | Codec (Opus Voice or Opus Music), quality from 0 to 10, and whether voice data in the channel is encrypted |
| **Limits & Type** | Permanent, semi-permanent or temporary (with the delay before an empty temporary channel is deleted), the **default channel** switch, max clients, max family clients and the talk power needed to speak |
| **Advanced** | Sort position, phonetic name (how text-to-speech should say the name), banner image URL and how the banner is fitted |

Two settings that are easy to misread:

- **A server has exactly one default channel.** Switching it on here takes the flag away from whichever channel had it.
- **Max family clients** counts the channel and all its sub-channels together. *Inherited* takes the limit from the parent.

## Extra channel permissions

The create dialog, the edit dialog and [Edit Selected](#editing-several-channels-at-once) have a collapsible **Additional parameters** section below the other fields. It holds ten channel permissions that are often set on a fresh channel:

- the power needed to **join**, **subscribe**, **modify** and **delete** the channel, and the power needed to **see its description**
- the power needed to **browse**, **download**, **upload** and **rename** files in the channel and to **create folders** there

How it behaves:

- **An empty field means "not set".** Only filled fields are written. In the edit dialog the current values are loaded when it opens; Save writes only the fields you changed, and a field you empty is removed from the channel.
- **Whole numbers only**, the same range TeamSpeak accepts for a permission value (`-1` is allowed).
- **Creating several channels at once** applies the same values to each of them, and so does **Edit Selected** for the ticked channels. There an empty field leaves each channel's value as it is; to remove a permission, use the edit dialog of that one channel.
- **A channel is never undone because a permission was refused.** The channel is created or its other settings are saved first; a refused permission is reported afterwards with the channel's name, the permission and TeamSpeak's reason, and the edit dialog stays open so you can try again.
- **The section needs the permissions.edit right** — see [Users and Roles](Users-and-Roles). Without it the dialogs look as before.

These are ordinary channel permissions: they also appear on the *Channel* layer on the [Permissions](Permissions) page, and changing them there changes the same thing. A refusal usually has the same cause as for the icon — see [When the icon is refused](#when-the-icon-is-refused).

## Editing several channels at once

Tick the boxes in front of two or more channels and press **Edit Selected**. (With a single ticked channel the button opens its [full edit dialog](#editing-one-channel) instead, and the channel stays ticked after saving.) You choose which of **codec, codec quality, needed talk power and permanent** to apply — only the ticked fields are written, everything else on each channel stays as it is. With the **permissions.edit** right the dialog also has the [extra channel permissions](#extra-channel-permissions); filled fields there are written to every ticked channel even if no other field is ticked. If some channels refuse, a window lists them with the reason.

## Channel icons

A channel can show an icon from the virtual server's **icon pool**. TeamSpeak clients show it next to the channel's name, and so do the [server widgets](Widgets#channel-icons).

- In the **General** tab, **Choose icon...** opens a picker with the icons already in the pool, and the **×** next to the icon removes it. The picker only chooses: to add an icon, upload it on the [Icons](Icons) page first.
- **Choosing needs the SSH credentials of the server connection.** TeamSpeak's WebQuery has no file-transfer commands, so the picker and the Icons page read the pool over SSH ServerQuery. Without them the picker says so — see [Getting Started](Getting-Started#why-ssh-is-optional-and-what-you-lose-without-it).
- **The icon is a channel permission.** On TeamSpeak 6 a channel's icon is the channel permission `i_icon_id`; Save sets or removes that permission. So it also shows up on the *Channel* layer on the [Permissions](Permissions) page, and changing it there changes the same thing. Sub-channels do not inherit it.
- **The other settings are saved first, then the icon**, and only if you changed it. If the icon is refused, the dialog stays open, the message says that the other settings were saved, and the icon stays selected so you can try again.

If you manage channels over the query interface yourself, see [Tips and Pitfalls](Tips-and-Pitfalls#permissions): `channeledit` does not accept `channel_icon_id`.

### When the icon is refused

Changing a permission is checked against your account's *permission modify power*, and the message tells you which check failed:

- **"This channel requires more channel permission modify power than your account has"** (TeamSpeak's error 2568, naming `i_channel_needed_permission_modify_power`). Every channel carries the power needed to change *its* permissions, and a channel made by the query admin asks for the query admin's — 100 on a default server, and that includes channels created in this app as long as it connects as the query admin. A regular Server Admin (75 by default) cannot change such a channel's icon until the value on the channel is lowered, or the change is made with a stronger account.
- **"Your permission modify power is too low to change icons"** (error 2570). Your account's permission modify power is below what the server requires for `i_icon_id` (the `i_needed_modify_power_icon_id` permission).

Assigning an icon does not need `b_icon_manage`. Checked on TeamSpeak 6.0.0-beta13.1.

## Deleting

The delete button asks for confirmation. Before the channel goes, the manager takes a backup with a snapshot of the virtual server ([Backups](Backups#before-a-deletion)). For admins the "deleted" notice then offers **Bring back from the backup**: it opens the snapshot comparison with that backup and the channel already ticked, so it can be [brought back on its own](Server-Maintenance#restoring-single-groups-and-channels) - with a new ID, and files that were in it do not come back.

**Several channels at once:** tick them and press **Delete Selected**. The confirmation lists the channels that will go; their sub-channels go with them, so a ticked sub-channel of a ticked channel is not listed separately. One backup is taken first, and the notice offers the same way back. If some channels cannot be deleted, a window lists them with the reason. Deleting needs the **channels.delete** right.

***
v0.16, last edited 25.12.2026
