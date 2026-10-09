# Moderation

Three admin-only pages deal with people behaving badly on a virtual server, or with a message that has to reach a client who is not there: **Bans** (in *Security* in the navigation), **Complaints** and **Offline Messages** (both in *Content*). They show and change what the TeamSpeak server itself keeps — nothing here is stored by the manager.

Kicking, banning and moving people who are connected right now is on the [Clients](Clients) page; banning someone from the list of everybody the server has seen is on the [Client Database](Client-Database#banning).

## Bans

The **Bans** page is the server's ban list: every ban rule that is active on the selected virtual server, however it got there — made here, from the Clients page, the Client Database, a bot flow, the [Query Console](Query-Console) or the TeamSpeak client itself. A ban made from the [Connection Journal](Connection-Journal#banning-an-address) on a TeamSpeak server lands here too, and is lifted here.

* **Columns:** the last nickname the banned client used, the address, the unique ID, the nickname pattern, the reason, how long the ban lasts, when it was made and by whom. The search field narrows by last nickname.
* **A ban rule can name an address, a nickname pattern, a unique ID — or several.** TeamSpeak 6 matches the **address** and the **nickname** as *patterns* (regular expressions) that must fit the **whole** value, ignoring capitalisation, and the unique ID exactly. A rule that names more than one only matches when *all* of them do. In a pattern a dot stands for any character, so write `\.` for a literal dot.
* **Add Ban** asks for what the rule names (*IP address*, *Name (regex)* or *Unique ID*), the value, an optional reason and the duration: one hour, one day, one week, 30 days or permanent. The examples in the field — `192.168.1.*`, `.*bad.*` — show the pattern style. A rule on an address or a name is a pattern, so a careless one can lock out far more people than you meant; to ban one connected person precisely, use the Client Database, which builds an exact rule from the profile.
* **The bin at the end of a row lifts the ban** straight away, without asking.

A ban on the TeamSpeak server keeps clients out of *TeamSpeak*. It does not stop anybody from opening this web interface — for that, see the web bans of the Connection Journal.

## Complaints

**Complaints** lists the complaints that clients have filed against each other on the virtual server: who complained (*From*), about whom (*About*), the text and when. The search field searches the text.

The page is read-only. Listing complaints needs the permission `b_client_complain_list` on the account the manager connects with; without it TeamSpeak refuses the request. To act on a complaint, ban or kick from the [Clients](Clients) or [Client Database](Client-Database) page.

## Offline Messages

TeamSpeak lets a client leave an **offline message** for another client's unique ID, to be read the next time that client is online. The **Offline Messages** page is the manager's window onto this:

* **The list** is TeamSpeak's `messagelist`: the offline messages in the inbox of the account the manager connects with — not a server-wide list. It shows subject, date and whether a message was read; the eye opens one, the bin deletes it (without asking).
* **Compose** sends an offline message: the recipient's **unique ID**, a subject, and the text. Copy the unique ID from the [Client Database](Client-Database#one-profile) (the copy button in a profile).

**Known limitation (frontend 3.77.1):** the page looks for a sender name and a message text in the list, which TeamSpeak's `messagelist` does not contain — it returns the sender's unique ID, the subject, the date and the read flag. So the **From** column shows a dash and a message opens with its subject only. Composing and deleting use TeamSpeak's `messageadd` and `messagedel`.

***
v0.1, last edited 09.10.2026
