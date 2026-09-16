# Users and Roles

> 🚧 This page is still being written. The short version is below.

Four roles, all except Admin scoped to the server connections you assign them:

| Role | Can do |
|---|---|
| **Admin** | Everything, including settings and user management |
| **Viewer** | Read-only, on assigned servers |
| **Bot Operator** | Viewer, plus full control of Bot Flows and Music Bots on assigned servers |
| **Music Operator** | Viewer, plus Music Bots only |

Assign which servers a non-admin may see per user, in **Settings → Users → Server Access**. Without at least one assigned server they will see nothing after logging in.

**Safety rails, enforced on the server and not merely hidden in the UI:** an admin cannot remove their own admin role, disable or delete their own account, and the last remaining active admin cannot be demoted, disabled or deleted by anyone.

**Sign-in options:** local accounts, two-factor authentication (TOTP with one-time recovery codes, optional for every role, with a 15-day trusted-device option), and Single Sign-On through any standard OpenID Connect provider — Authentik, Keycloak, Authelia, Zitadel and others — configured under Settings → SSO. A first-time SSO login is always created as a Viewer; promote manually.

Each user's active sessions are listed under Settings → Users, and can be revoked individually or all at once to force a re-login.

***
v0.2, last edited 17.09.2026
