# Themes and Appearance

The interface has a base theme and an accent colour, and they combine freely — nine base themes times ten accents. Both, and the interface language, are chosen under **Settings → WebGui**.

- **Six dark themes:** Command Deck, OLED-Black, Graphite, Carbon, Frost, Deep Forest.
- **Three light themes:** Daylight, Paper, Frost Light.
- **Ten accent colours**, applied on top of whichever base you pick.

## Installation default vs. personal choice

There are two layers, and it's worth knowing which is which:

- **The admin sets the installation-wide default** under **Settings → WebGui** (*Installation Default Base Theme* and *Installation Default Accent*). That's what a brand-new user, or anyone who hasn't chosen for themselves, sees.
- **Every user can override both the theme and the accent for themselves** (*My Base Theme*, *My Accent*), and that choice lives in their own browser. It doesn't change anyone else's view and doesn't touch the installation default. *Reset to installation default* drops the personal choice again.

So if the app doesn't look the way you set it as admin, that's expected — a user who picked their own theme keeps it. Clearing site data in that browser drops the personal choice and falls back to the installation default.

## Language

The interface is available in **English, German and French**. **Settings → WebGui → My Language** switches it, for every role.

- **The choice belongs to the account**, not to the browser: it is saved with the user and follows them to any device or browser they sign in on.
- **Before signing in** — the login and first-time setup screens — the interface has no account to ask, so it follows the **browser's own language** (and falls back to English for a language it does not have). The choice made once is remembered in the browser as well, for the next visit to the login page.
- **The public [widget](Widgets) page** shows in the visitor's browser language and leaves nothing behind in the visitor's browser.
- **Translations are community work** on [Crowdin](https://crowdin.com/project/ts6forkmanager); a finished translation reaches this repository by itself. A new language shows up in the language menu without any change to the code once its translation file exists. What the interface stores in the browser is listed under [Privacy and Hosting](Privacy-and-Hosting#what-the-app-keeps-in-the-browser).

TeamSpeak's own error messages that appear in the interface are translated where the app has a translation for them; the text of anything that TeamSpeak sends as free text (a channel name, a server log line) is shown as it arrived.

***
v0.2, last edited 09.10.2026
