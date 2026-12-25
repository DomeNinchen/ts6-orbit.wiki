# Server Widgets

A widget is an embeddable, public snapshot of a server — the kind of live status banner you put on a website or forum so visitors can see who's online without opening TeamSpeak. A widget can also be a complete [public server page](#the-public-server-page) with the channel tree and join links. You manage them from the **Embed widgets** button on the Dashboard. It needs the permission *Embed widgets and public server pages*, which only Admin holds by default; under Settings → Roles it can be given to other roles, and someone who holds it sees and changes only the widgets of the virtual servers they can access. Not to be confused with the dashboard's own [tiles](Dashboard#arranging-the-tiles), which every user arranges for themselves.

The widget manager follows the server selector (from frontend 4.26.0): with a single server chosen it lists the widgets of that virtual server, with **All servers** those of every virtual server you can access. If there are widgets on other servers, a notice above the list says how many, and **Show all servers** in it lists them all without closing the dialog.

## Creating one

In the widget manager, **Create** and set:

- **Name** — for your own reference.
- **Server** and **Virtual Server ID** — which server it reports on. The server chosen in the server selector is filled in; with **All servers** it is the last single one you had chosen.
- **Theme** — a visual style for the rendered banner.
- **Show Channel Tree** / **Show Clients** — what the widget includes.
- **Hide Empty Channels** and **Max Channel Depth** — trim a large tree down to something that fits in a banner (the public page always shows the full depth).
- **Show Channel Banners** — the banners of the channels, see [below](#channel-banners); off for a new widget.
- **Display** — *Simple widget* (the banner) or *Public server page*.
- **Visible channels** — *All channels*, or only the ticked ones (see [below](#choosing-the-visible-channels)).
- **Public address for join links** — optional; see [below](#the-public-server-page).

## Who counts as online

A widget's user count leaves out ServerQuery logins. An admin can narrow it further in a widget's **Edit** view, under *Online count of the embed widgets*: tick server groups whose clients should not be counted, and turn on *Don't count this manager's music bots* to leave out its own music bots. The setting belongs to the virtual server, so it applies to **every widget of that server**, and it is separate from the [dashboard's own setting](Dashboard#who-counts-as-online). Only the number changes; a widget's channel tree still lists every client. Users in channels a widget [hides](#choosing-the-visible-channels) are never counted.

## Choosing the visible channels

With *Selected channels* the dialog lists the channel tree with a tick box per channel. Ticking a sub-channel ticks the channels above it too, because a channel only shows when everything above it shows; unticking a channel unticks what is below it. Hidden channels and the users in them are left out everywhere the widget is public: the live page, the JSON, both images and the online count. A channel created later stays hidden until you tick it, so a new private channel never appears by surprise.

## Spacer channels

Spacer channels look in every widget — the live page, the public server page and both images — the way the TeamSpeak 6 client shows them: a separator line, an empty row, or text that is aligned or repeated across the row, depending on the name. Only permanent channels at the top level count as spacers, as in the client; anywhere else such a name is an ordinary channel. Sub-channels of a spacer, and users sitting directly in it, are listed one level below it (always expanded); the channel selection applies to them like to any other channel, so a hidden sub-channel stays hidden. The **Channels** page in the manager shows spacers the same way and keeps their edit, delete and drag actions.

## Channel icons

A channel with an icon of its own shows it left of its name in place of the `#`: on the public server page, in the live widget and in the SVG and PNG images (from backend 4.19.0 and frontend 4.27.0). There is no switch for it. You choose a channel's icon in its [edit dialog](Channels#channel-icons).

* **It needs the connection's SSH access**, because icons are files on the TeamSpeak server and WebQuery has no file-transfer commands (see [Getting Started](Getting-Started#why-ssh-is-optional-and-what-you-lose-without-it)). Without it the `#` stays.
* **Some channels never show one:** spacer channels, as in the TeamSpeak 6 client, and channels with one of the icons that are built into TeamSpeak (IDs below 1000), because there is no file for those.
* **Only icons the widget shows are handed out.** The icon of a [hidden channel](#choosing-the-visible-channels) stays hidden too.
* **At the first visit they appear one after another.** The manager asks TeamSpeak for one file at a time, so that its flood protection does not step in, and remembers them afterwards. An SVG or PNG image requested in that moment can still show some `#`; a few seconds later the missing icons are in it.

If an icon is missing, the backend log says why, in a line that begins with `[Widget]`: for example no SSH access, or a file that is no longer on the server. After you fixed the cause it can take up to about ten minutes until the manager looks again; then reload the page.

## Channel banners

The live widget and the public server page show the banner of a channel as a strip behind its name, the way the TeamSpeak 6 client does in its channel tree; on the public page the channel's card also shows the whole picture. The SVG and PNG images never contain banners. **Show Channel Banners** in the widget dialog switches them on or off for one widget. A new widget starts without them (from frontend 4.22.0); a widget you already had keeps its setting.

A banner shows when all of this is true:

* **The picture is stored on the TeamSpeak server or has an `https://` address.** On the server it can lie in the files of any channel; the easiest way is **Make channel banner** on the [Files](Files) page. A banner with an `http://` address is not shown, because the TeamSpeak 6 client does not load it either.
* **A guest could see it in TeamSpeak too, or you released its channel.** A picture is left out if the channel it is stored in needs more file download power (`i_ft_needed_file_download_power`) than the server's default group has (`i_ft_file_download_power`). You can change one of the two permissions, store the picture in an open channel, or [release the channel](#releasing-a-channel-for-banners).
* **It is not stored in a channel with a password.** Files of such a channel never appear. The password channel itself can carry a banner that is stored elsewhere.
* **It is an image** (PNG, JPEG, GIF, WebP or SVG) **of at most 2 MB.** Bigger pictures are not scaled down, they are left out.
* **The manager can reach it.** For pictures on the TeamSpeak server it needs the connection's SSH access, as for the [channel icons](#channel-icons) and the group icons. For an `https://` address the host has to be on the public internet: addresses in your own network are refused, on purpose, because everyone who may edit a channel can enter one.

Visitors get the pictures from the manager, never from another address. The manager keeps a picture for some minutes, so a file replaced under the same name can take up to about a quarter of an hour to change; a banner that points to a new file changes with the next refresh. On a page with many different banners they appear one after another at the first visit.

If a banner is missing, the backend log says why, in a line that begins with `[Banner]` (from backend 4.16.0): for example the download power that is needed and the one a guest has, a file that is too big, or the error of the TeamSpeak or web server. After you changed a permission in TeamSpeak it can take about ten minutes until the manager looks again.

### Releasing a channel for banners

With **Show Channel Banners** switched on, the widget dialog has the list **Channels released for banners** (from backend 4.16.0 and frontend 4.22.0). Pictures in the files of a ticked channel appear as banners even if guests cannot download them in TeamSpeak.

* **It covers every picture in the files of that channel.** Whoever may edit a channel can choose which of them is shown as a banner, so release only channels whose pictures may be public.
* **What counts is the channel the picture is stored in**, not the one that shows it. If the channel *News* shows a picture from the files of *Staff*, release *Staff*.
* **Every channel is ticked on its own**; the channels below it are not included. Channels with a password cannot be ticked.
* **The list belongs to one widget.** Another widget of the same server does not show these pictures unless you release the channel there too.
* **Taking a release back counts at once.** Only a browser that already loaded the picture may keep it for up to five minutes.

## The public server page

The display *Public server page* turns a widget into a page of its own for your community: a navigation bar with the server name, the full channel tree in the middle and a box with the server address, the online count and a **Join server** button. At the bottom it carries the TS6 Orbit logo and tagline *Beyond Server Management*, with a small logo at the end of the navigation bar; both link to the project on GitHub, and the logo comes from the manager itself, nothing from other sites. It works on phones as well (the box moves above the tree).

* **Join links.** A click, tap or Enter on a channel opens its card with the [banner](#channel-banners), if it has one, and a button with a `ts3server://` link that opens TeamSpeak and joins that channel. Password-protected channels show a lock and no link, and a channel the visitor may not join sends TeamSpeak to the default channel instead. TeamSpeak ignores such links when it is already connected to that server, which the page also tells the visitor. If visitors reach your server under a different name than the manager does (the manager often uses an internal address), enter that name in **Public address for join links**; empty uses the address of the server connection.
* **Users.** Pointing at a user (or tapping on a phone) shows a small card with nickname, status (online, away, idle, muted) and the icons of their server groups, with the group name on hover. The tree marks the status the way the dashboard's channel tree does: a moon for away, a crossed-out microphone for a muted microphone, and a clock for someone idle, meaning no input for 5 minutes (the dashboard's default limit). The page only shows *that* someone is idle, never for how long, and never the away message. Nothing else about a client is sent to the page. The page reads the server every 45 seconds, so a status change can take up to about a minute and a half to show. The group icons are read from the TeamSpeak server over the connection's SSH access, so a connection without SSH shows the page without them.
* **Addresses.** The page is reachable under its token link `/widget/<token>`, and optionally under a readable address `/s/<name>`: 3 to 40 characters, lowercase letters, digits and `-`, and each name only once. The readable address only answers while the widget is set to *Public server page*.
* **Language and look.** The page follows the visitor's browser language and the widget's **Theme**, and refreshes on its own every 45 seconds.

### About us, rules and FAQ

A public server page can also have an **About us**, a **Rules** and a **FAQ** section: About us is the place to introduce your community and say what the server is for. All three are set up at the end of the widget's edit form, each with its own switch; they exist only for the display *Public server page*, the simple widget never shows them.

* **Text.** About us, rules and FAQ answers take simple formatting: headings, **bold**, *italic*, bulleted and numbered lists, and links. The buttons above the text field insert the marks, and the **Preview** tab shows the result as the page will. Links work only with `http://` or `https://` and open in a new tab; anything else, HTML included, stays visible as plain text. Images are not possible, so the page still loads nothing from other sites.
* **FAQ entries.** Each entry needs a question and an answer. Add, change or remove entries, and change their order by dragging the handle (also with the keyboard: Space to pick up, arrow keys to move, Space to drop) or with the arrow buttons.
* **In the navigation.** A section that is switched off, or has no text or no entries, does not appear in the page's navigation at all. The order is fixed: channels, About us, rules, FAQ. The channel tree always stays the start page.
* **Limits.** About us and rules up to 20,000 characters each; up to 50 FAQ entries, each question up to 200 and each answer up to 4,000 characters.
* **When it shows.** A saved change reaches the page within the 45-second refresh.

There is one text per page, not one per language: write it in the language of your community.

Publishing it is up to you: a domain, HTTPS and your reverse proxy in front of the manager, which has to pass `/s/` through like `/widget/` when you use readable addresses.

### Making a page the start page of a domain

To have visitors of a domain land on one public page right away, let your reverse proxy answer the bare root address (`/`) with a temporary redirect to the readable address, and pass everything else on to the manager as before. Only the root itself may be redirected: the page loads its scripts, styles and data from other paths of the same domain. The address bar then shows `/s/<name>`; serving the page under `/` itself does not work, because the app decides what to show from the address.

In nginx, and in proxy managers built on it that let you add your own configuration to a host, the idea looks roughly like this:

```nginx
absolute_redirect off;
location = / {
    return 302 /s/your-page;
}
```

Use your page's name instead of `your-page`, and put it where your setup takes extra configuration for that host. `absolute_redirect off` keeps the redirect relative, so the browser stays on the scheme, domain and port it came in on, also when HTTPS ends at the proxy. Other proxies have their own redirect rule for a single path. To check it, ask for the root and look at the headers:

```bash
curl -sI https://your-domain.example/
```

The answer should be a `302` with a `Location` line ending in `/s/your-page`.

## How it's embedded — and the token

Each widget gets its own **token**, and that token is the public key to it: anyone with the URL can view the widget without logging in, and only that one widget's data is exposed. Three forms are served, all under `/api/widget/<token>/`:

| URL | Use |
|---|---|
| `…/<token>/image.svg` | Sharp vector image — best for a web page |
| `…/<token>/image.png` | Raster image — for places that won't render SVG, like some forum software |
| `…/<token>/data` | Raw JSON — if you want to build your own display |

There's also a live embed (an `<iframe>` snippet the manager gives you) for a self-updating banner rather than a static image. The manager's **SVG** and embed buttons copy the right URL or snippet for you.

Because the token grants public read access, treat it like a shared link: regenerating or deleting the widget invalidates the old URL. Widget responses are briefly cached, so a change on your server shows up within a short delay rather than instantly.

## Switching a widget off for a while

Each widget in the list has a switch next to **Delete**. Switching it off takes the widget offline without deleting it: the live page, the readable address, the JSON, both images, the channel and group icons and the channel banners answer as if the widget did not exist, so visitors cannot tell a switched-off widget from one that was never there. Images embedded in a forum or on a website stay empty for that time.

The widget stays in the list, marked **Disabled**, and keeps its settings, its token and its readable address; you can go on editing it. Switching it on again brings everything back under the same addresses. The change takes effect on the server right away; a browser that had the widget open just before can show the old state for up to 45 seconds.

## If the embedded widget stays blank

First check in the widget list that the widget is not [switched off](#switching-a-widget-off-for-a-while).

The live widget page (`/widget/<token>`) and the public server page (also under `/s/<name>`) are the only pages of the app that other sites may put in an iframe. Every other page refuses to be framed from another site, on purpose.

If the frame on the other site stays empty, the browser's developer console (F12) says why, usually a message like *"Framing … violates the following Content Security Policy directive: frame-ancestors"* or *"Refused to display … in a frame because it set X-Frame-Options"*. Two causes are worth checking:

* **An older frontend.** With the Docker images, frontend versions before **3.66.1** sent the strict "this site only" framing headers on the widget page as well, so the live embed was refused everywhere. Update the frontend. The SVG and PNG images are not framed, so they do not depend on this; they have a check of their own, see the next section.
* **A proxy that sets its own framing headers.** A reverse proxy or CDN in front of the app, configured to add `X-Frame-Options` or a `frame-ancestors` policy to the whole site, overrides what the app sends. Leave the paths `/widget/` and `/s/` out of that rule, or don't set the header there.

To see what actually arrives, ask for the widget page and look at the headers (any text works as a token for this check):

```bash
curl -sI https://your-manager.example/widget/test
```

There should be no `X-Frame-Options` line, and the `Content-Security-Policy` line should contain `frame-ancestors *`.

## If an SVG or PNG image stays blank on another site

The two images are meant to be loaded by other sites (an `<img>` tag, a forum's image code), so the backend lets exactly these two be embedded cross-site; its other responses keep the stricter default. If one of them shows as a broken image on the other site, two causes are worth checking:

* **An older backend.** Backend versions before **2.52.1** sent `Cross-Origin-Resource-Policy: same-origin` on the images like on everything else, and browsers refuse to show such an image on another site (Chromium-based browsers log `net::ERR_BLOCKED_BY_RESPONSE.NotSameOrigin` in the developer console). Update the backend. The JSON at `…/<token>/data` is read with an ordinary cross-origin request and is not affected by this.
* **A proxy that sets its own policy.** A reverse proxy or CDN in front of the app, configured to add a `Cross-Origin-Resource-Policy` header to the whole site, overrides what the app sends. Leave the path `/api/widget/` out of that rule, or don't set the header there.

To see what actually arrives, ask for one of your widget's image URLs and look at the headers:

```bash
curl -sI https://your-manager.example/api/widget/<token>/image.svg
```

The `Cross-Origin-Resource-Policy` line should say `cross-origin`.

## What it does and doesn't expose

A widget shows only what you enabled — channel tree and/or client list for the one virtual server, limited to the visible channels. Of a client it shows the nickname and status, and on the public page the server group icons; never the unique ID, IP address or TeamSpeak version. It's read-only and carries no management access whatsoever; the token can't be used against the rest of the API. Still, it *is* public, so don't enable the client list on a widget if who's connected is something you'd rather not put on a public page. The same goes for About us, rules and FAQ: while a section is switched on, its text is public; while it is off, the text stays in the manager and is not sent to the page.

The live page and the public server page store nothing in the visitor's browser and show no storage notice, because they are opened by visitors or sit on somebody else's site; see [Privacy and Hosting](Privacy-and-Hosting#widgets-on-other-sites).

***
v0.21, last edited 25.12.2026
