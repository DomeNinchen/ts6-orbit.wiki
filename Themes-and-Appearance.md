# Themes and Appearance

The interface has three appearance choices that combine freely: a layout, a base theme and an accent colour. All three, and the interface language, are chosen under **Settings → WebGui**.

- **Two layouts:** Cockpit and Lounge (see below).
- **Seven dark themes:** Command Deck, OLED-Black, Graphite, Carbon, Frost, Deep Forest, Petrol.
- **Four light themes:** Daylight, Paper, Frost Light, Chalk.
- **Ten accent colours**, applied on top of whichever base you pick.

## Layouts

The layout decides how the interface is arranged and set; colours come from the base theme and accent either way.

- **Cockpit** is the original look and the default: a sidebar with every page, the dashboard as a grid of tiles, a lot on screen at once. On a screen narrower than a tablet (below 768 px) the sidebar is not shown next to the page; a menu button in the header opens it as a drawer, which closes again when you pick a page, press Escape or tap beside it. On wider screens the sidebar stays, collapsed or expanded as you left it.
- **Lounge** puts the navigation on top in two rows — the sections as tabs, and under them every page of the open section as plain links. Text is set larger in Source Sans 3 and Bricolage Grotesque, cards become sections under a heavy rule, and tables have no frame. The dashboard opens with the server name and one sentence (who is here, how long the server has been up, channels and ping) instead of the four number tiles; the other tiles follow below. The header shows the logo with the name TS6 Orbit and the tagline "Beyond Server Management" below it; on narrow screens only the logo. Both navigation rows and the page itself are centred in the window, with **Settings** at the right end of the upper row. On a phone both navigation rows scroll sideways.

Petrol and Chalk were made for Lounge but work with both layouts, as do all the other themes. Switching the layout keeps the page you are on.

**Accent in the Cockpit sidebar:** the section headings of the sidebar (Overview, Management, ...) show in the accent colour. With Chalk, whose sidebar is dark, the sidebar uses lighter tones of the accent so headings and the active page stay readable.

**Red accent:** with red as the accent, delete buttons, delete icons and error colours turn orange, so a delete action never looks like a main action.

## Finding a page quickly

The **Search** button in the header opens a search over the pages, the Settings tabs and the objects of the selected server; the keyboard shortcut is **Ctrl+K** (**Cmd+K** on a Mac), from any page. In Cockpit on a phone the button sits at the top of the menu drawer instead of the header.

- **Type part of a name** in the interface language or in English; case, accents (Polish `ł` counts as `l`) and umlauts written out (`ae`, `oe`, `ue`) do not matter, and several words narrow the list down.
- **Server objects** appear once you type: online clients, channels, server and channel groups, bot flows of the selected virtual server and music bots of the selected connection, a handful of each kind. Picking one opens its page right at it: the client list filtered to that name, the channel unfolded and outlined, the server group selected, the channel group or music bot outlined, the flow in its editor.
- **Offline clients** come from the [client database](Client-Database), for roles that may open that page: from three characters on, once you pause typing, by nickname, or by unique ID when you paste one. The newest few are listed and open the profile's details; when there are more, the last entry opens the Client Database page with that search. TeamSpeak does this matching itself, so umlauts must be typed as they are there. Clients that are online right now only appear once, as online clients.
- **It lists only what you may open**: exactly the pages your navigation shows for your role and the selected server, the Settings tabs your role has, and only the kinds of objects whose page you may open. It is a shortcut, not a way around a permission. On a connection without WebQuery, clients, channels and groups are left out and the search says so.
- **Arrow keys, Enter and Escape** move, open and close it; with an empty search field it shows what you last opened from it, pages and objects alike (an object that no longer exists drops out). That short list is kept in this browser only (see [Privacy and Hosting](Privacy-and-Hosting#what-the-app-keeps-in-the-browser)).
- Opening the search loads the lists it needs once; typing asks the server nothing.

## Installation default vs. personal choice

There are two layers, and it's worth knowing which is which:

- **The admin sets the installation-wide default** under **Settings → WebGui** (*Installation Default Layout*, *Installation Default Base Theme* and *Installation Default Accent*). That's what a brand-new user, or anyone who hasn't chosen for themselves, sees.
- **Every user can override the layout, the theme and the accent for themselves** (*My Layout*, *My Base Theme*, *My Accent*), and that choice lives in their own browser. It doesn't change anyone else's view and doesn't touch the installation default. *Reset to installation default* drops the personal choice again.

So if the app doesn't look the way you set it as admin, that's expected — a user who picked their own layout or theme keeps it. Clearing site data in that browser drops the personal choice and falls back to the installation default.

## Language

The interface is available in **English, German, French, Polish, Russian, Simplified Chinese and Brazilian Portuguese**. **Settings → WebGui → My Language** switches it, for every role.

- **The choice belongs to the account**, not to the browser: it is saved with the user and follows them to any device or browser they sign in on.
- **Before signing in** — the login and first-time setup screens — the interface has no account to ask, so it follows the **browser's own language** (and falls back to English for a language it does not have). The choice made once is remembered in the browser as well, for the next visit to the login page.
- **Dates and times follow the chosen language** — both their format and relative times such as "2 hours ago" — rather than the browser's own regional settings. A language whose texts are not translated yet still gets its own date format.
- **The public [widget](Widgets) page** shows in the visitor's browser language and leaves nothing behind in the visitor's browser.
- **Translations are community work** on [Crowdin](https://crowdin.com/project/ts6forkmanager) (French, Polish, Russian, Simplified Chinese and Brazilian Portuguese); new translations are taken into this repository from time to time with a release, also for a language that is not finished yet. A text nobody has translated yet shows in English instead of staying blank. A new language shows up in the language menu without any change to the code once its translation file exists. What the interface stores in the browser is listed under [Privacy and Hosting](Privacy-and-Hosting#what-the-app-keeps-in-the-browser).

TeamSpeak's own error messages that appear in the interface are translated where the app has a translation for them; the text of anything that TeamSpeak sends as free text (a channel name, a server log line) is shown as it arrived.

***
v0.19, last edited 26.12.2026
