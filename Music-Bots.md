# Music Bots

A music bot is a real TeamSpeak client this app connects to your server. You can run several per server, each with its own queue, volume and playback state.

## Chat commands

Once a bot is in a channel, anyone in that channel can control it by typing in the channel chat. This is how most people use it day to day — no web interface needed.

| Command | Description |
|---------|-------------|
| `!radio` | List available radio stations |
| `!radio <id>` | Play a radio station |
| `!play <url, search terms, or Spotify track link>` | Play immediately. Search terms are resolved via YouTube search, Spotify links via their public page |
| `!play` | Resume paused playback |
| `!queue <url, search terms, or Spotify track link>` (alias `!add`) | Add to the queue without interrupting what's playing |
| `!stop` | Stop playback — replies "Nothing was playing." if there wasn't any |
| `!pause` | Toggle pause and resume |
| `!skip` / `!next` | Next track in the queue |
| `!prev` | Previous track |
| `!vol` | Show the current volume |
| `!vol <0-100>` | Set the volume |
| `!np` | Show the current track |
| `!stream <url, search terms, or Spotify link> [preset]` | Start or switch a video stream; optional trailing `480p`, `720p` or `1080p` |
| `!stopstream` | Stop the video stream, independently of audio playback |
| `!viewers` | List the clients currently watching the video stream |

## The media library

Audio and video live in a shared folder on the backend (`MUSIC_DIR`, see [Configuration](Configuration)). You can get files in there three ways:

* **Upload** through the Library tab
* **Download by URL** through the Library tab — kept permanently
* **Scan for new files**, which picks up anything already sitting in the folder, for instance a volume shared with another application

New uploads and downloads are sorted into `music/` and `video/` subfolders automatically; anything sitting loose in the root is still found.

> **"Keep played songs"** (Settings → YouTube) controls only the ad-hoc downloads made by `!play`, `!queue` and `!stream`. Turn it off and those are deleted about an hour after playing, to save disk space. Anything you added deliberately through the Library tab is always kept.

## Video streaming

Sources can be YouTube, Twitch, a direct URL, or a video already in your library. YouTube and Twitch sources are downloaded once before playback starts rather than streamed live from the CDN — that avoids a rate-limited source and gives noticeably better quality, at the cost of a short wait before the stream begins.

Quality presets are 480p, 720p and 1080p. The web interface has a preview player with a mute toggle, and a live viewer list where you can remove individual viewers.

Video needs the sidecar container running, and its UDP ports reachable — see [Deployment](Deployment), which covers the single most common reason streaming fails.

## The bot's appearance

From the Create/Edit dialog you can set a custom avatar and a description template that updates live.

Description placeholders:

| Placeholder | Meaning |
|---|---|
| `{title}` | Title of the current track |
| `{artist}` | Artist, if known |
| `{remaining}` | Time left in the **current track**, formatted (`"42 min"`, `"1h 5min"`); empty for live streams |
| `{remaining_min}` | Time left across the **whole queue** — this track plus everything after it — as plain minutes; empty while the current track's length is unknown |
| `{elapsed}` | Time played so far |
| `{duration}` | Total track length; empty for live streams |
| `{queue_length}` | Number of tracks still queued after this one |

The description refreshes whenever something actually changes, plus roughly every 30 seconds while playing — but only if your template contains a time placeholder, so it isn't polled needlessly otherwise. When nothing is playing it shows an idle form rather than going blank.

> ⚠️ **The avatar is currently broken by a TeamSpeak 6 server bug**, not by this app: it displays correctly to TS6 clients but hangs on "Loading Image" in TS3. This was isolated to the server software and [reported upstream](https://github.com/teamspeak/teamspeak6-server/issues/122). The description template is unaffected.

## Age-restricted and members-only content

yt-dlp needs cookies for those. Manage them under **Settings → YouTube** — upload a `cookies.txt` or paste its contents. They are validated against YouTube on upload, every six hours, and on demand, because cookies rotate and quietly go stale; a banner appears when they stop working.

***
v0.3, last edited 17.09.2026
