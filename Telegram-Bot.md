# Telegram Bot

An optional bot for a private Telegram chat, meant as a small remote control for the most common tasks. It does not replace the web interface. It is **off by default**.

The current version links Telegram accounts and knows `/help` and `/unlink`. The server functions (online list, moving, kicking, server groups and messages) follow in a later version.

## How it works

* The bot belongs to **your** installation: you create it in Telegram and give the manager its token.
* The manager asks Telegram for new messages itself (long polling). It only makes outgoing connections to Telegram, so the manager needs no public address and works behind a router or firewall that allows outgoing HTTPS.
* Only **manager users** who have linked their own Telegram account can use it. The bot then acts with exactly that user's role and server access. It checks both again on every message, so a role change or a disabled account applies at once.
* It only answers in **private chats**. Group chats are ignored. A Telegram account that is not linked only gets a short hint on how to link one.

## Switching it on

Admins only, under **Settings → Telegram**:

1. In Telegram, create a bot with **@BotFather** and copy the token it gives you.
2. Paste the token, switch **Bot switched on** on and save.
3. The state changes to **Running as @yourbot**. If it shows an error, the message says why, for example that Telegram does not accept the token.

The token is stored encrypted and never shown again; the page only says whether one is stored. To replace it, paste a new one; **Remove token** deletes it and switches the bot off.

**Bot API address** stays empty for Telegram's own server. Change it only if you run your own Bot API server.

Give the manager a bot of its own and do not use the same bot in another program (see [Troubleshooting](#troubleshooting)).

## Linking your Telegram account

Under **Settings → Account → Telegram**. The card shows up when the bot is running and your role may use it:

1. **Create code** shows a one-time code. It is valid for 10 minutes and only once.
2. Send it to the bot as `/start CODE`, or use **Open in Telegram**: it opens the chat with the bot, and pressing **Start** there sends the code.
3. The card then shows **Linked** and the Telegram name.

One manager account has one Telegram account, and one Telegram account belongs to one manager account. A new link replaces your old one. **Unlink** on the card, or `/unlink` in the chat, removes it; that works even if your role no longer may use the bot.

## Who may use it

The permission **Use the Telegram bot** (Settings → Roles). By default **Admin** and **Server Admin** have it. If you changed the Server Admin role before this feature arrived, tick it there by hand. Every action through the bot still needs its own permission, the same as in the web interface.

Linking and unlinking are written to the [Change Log](Change-Log), marked "via Telegram". Admins see every linked account under **Settings → Telegram** and can remove a link there.

## Privacy

While the bot is used, what it sends goes through Telegram and stays in the chat history there: nicknames, channel names and message texts. The manager itself stores only the link: the Telegram user ID, name and username. See [Privacy and Hosting](Privacy-and-Hosting#what-your-own-hosting-adds).

## Troubleshooting

* **The state stays on error:** check that the manager can reach the Bot API address over HTTPS (outgoing firewall or proxy), and that the token is the current one from @BotFather.
* **Another program uses the same bot:** the two get in each other's way - the manager removes a webhook the other program set, and messages may reach only one of them. Give the manager a bot of its own.
* **The code is rejected:** codes run out after 10 minutes and work once. After several wrong codes from one Telegram account, wait 15 minutes.

***
v0.1, last edited 08.12.2026
