# Configuration

> 🚧 This page is still being written. The environment variable tables will move here from the README.

Planned content:

* **Backend environment variables** — currently in the [README](https://github.com/DomeNinchen/ts6forkmanager#environment-variables)
* **Sidecar environment variables** (video streaming) — currently [here](https://github.com/DomeNinchen/ts6forkmanager#environment-variables--sidecar-video-streaming)
* Which settings live in the database and are changed in the UI rather than in `.env`
* Where data is stored, and what to back up

Two that matter from the start:

* **`JWT_SECRET` is required.** The backend refuses to start in production without it.
* **`ENCRYPTION_KEY` is optional but recommended.** It encrypts stored credentials — API keys and SSH passwords. If unset, `JWT_SECRET` is used instead, which means rotating that secret would make stored credentials unreadable.

Generate both with:

```bash
echo "JWT_SECRET=$(openssl rand -base64 32)" >> .env
echo "ENCRYPTION_KEY=$(openssl rand -base64 32)" >> .env
```

***
v0.2, last edited 17.09.2026
