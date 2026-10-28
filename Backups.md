# Backups

The **Backups** page (sidebar, *Security*) backs up this app's own database: on demand, or on a schedule, while the app keeps running. It lists the backups with their time, kind, size and backend version, tests a backup without replacing anything, and downloads it. The page is for admins only, because a backup holds everything the database holds.

## What is in a backup, and what is not

A backup is a complete copy of the manager's database at one moment:

* users, their roles and server access, password hashes and two-factor secrets,
* the server connections, including their WebQuery API keys, Bot Identity and SSH login,
* bot flows with their variables and execution history, music bots, songs, playlists, radio stations and request history,
* embed widgets, the app's settings, and the logs the app keeps (Change Log, Connection Journal, query console trail, statistics).

Not in it:

* **the key.** The stored credentials and two-factor secrets are encrypted with `ENCRYPTION_KEY` from the `.env` (or `JWT_SECRET` when that is empty). The key is never part of a backup ([see below](#the-key)).
* **the music and video files** in the music library. The backup has their entries, not the files; back up the music volume separately if you need it ([Deployment](Deployment#what-to-back-up)).
* the YouTube cookie file and the downloaded country database, which can be put back or downloaded again,
* **the TeamSpeak server itself**: its channels, groups and permissions. Those are saved with a snapshot on the [Server Maintenance](Server-Maintenance#snapshots) page.

## The key

Without the key a backup still restores users, flows and settings, but the stored TeamSpeak credentials, the SSH logins, the music bots' TeamSpeak identities and everybody's two-factor secrets cannot be read. The backend still starts, with those parts switched off ([what happens and what to do](Troubleshooting#restoring-the-database-from-a-backup)). Keep the `ENCRYPTION_KEY` (or `JWT_SECRET`) somewhere separate from the backups: in a password manager, say, not on the same disk.

The **Test** button ([below](#testing-a-backup)) checks whether the running key can read a backup's encrypted values.

## Backing up now

**Back up now** writes a copy while the app keeps running - music bots keep playing, flows keep running. Before writing, it checks that at least **twice the database's size** is free on the volume; if not, nothing is written and the page says how much is free and how much is needed. A backup that is cut off half way (the container stopped, the disk filled up) never shows up as a backup; what is left of it is removed by the next run.

Every backup gets a small description next to it: the backend version that wrote it, the database migrations it contains, its checksum and size. The page shows the size of the database and the free space next to the button.

## The schedule

Switch on **Back up automatically**, pick a time and the days. The time is the **server's clock**, which in a Docker container is usually UTC, not your own time zone; the page shows the server's current time and time zone below the field.

**Keep** says how many scheduled backups stay (the newest 7 unless you change it); an optional **maximum age in days** removes older scheduled ones as well. Backups made with *Back up now* are not counted and stay until you delete them.

When a backup fails - scheduled or not - the page shows a notice with the reason at the top. A failed scheduled run is also written to the [Change Log](Change-Log) as a change by *system*.

## Testing a backup

**Test** checks a backup the way a restore would, on a throwaway copy, without replacing anything:

* **Integrity:** the file is a complete, undamaged database.
* **Checksum:** the file is still exactly what was written (not for the copies taken before an update, which have no description).
* **Version:** whether this backend can take it. A backup from an older version is fine - the missing migrations would be applied. A backup from a **newer** version cannot be used by this one. A backup from before versioned migrations is checked when the backend starts.
* **Key:** a sample of the encrypted values, decrypted with the running key. If any fail, the backup was written with another key.

## Downloading

The download arrow gives a ZIP with the database and its description. The download link works once and only for a minute. Every download appears in the [Change Log](Change-Log), because a backup contains password hashes and encrypted credentials. Keep downloaded backups as private as the server itself.

## Where the backups are

On the backend's data volume, next to the database: the page's own backups in `data/backups/managed/`, the copies taken before an update one level up in `data/backups/`. Only the backend's user can read them.

**A backup on the volume is gone with the volume.** It helps after a mistake or a broken update, not when the disk or the server is lost: download the ones that matter, or include the volume in your server's own backups ([Deployment](Deployment#what-to-back-up)).

## Copies taken before an update

Before the backend applies a database migration at start, it takes a copy on its own ([Deployment](Deployment#what-the-backend-does-when-it-starts)). These copies appear in the list as **Before update**, with the version that was about to start. They can be tested and downloaded here, but not deleted: their number is set by `DB_BACKUP_KEEP`. The schedule's rotation and theirs never remove each other's files.

## Restoring

How to put a backup back in place of the running database is described in [Troubleshooting](Troubleshooting#restoring-the-database-from-a-backup). Test the backup first.

***
v0.2, last edited 28.10.2026
