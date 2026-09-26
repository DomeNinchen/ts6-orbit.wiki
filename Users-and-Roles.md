# Users and Roles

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

## Setting up Single Sign-On

Under **Settings → SSO**, point the app at any standard OpenID Connect provider:

1. **Issuer URL** — the provider's base URL. Its discovery document must be reachable at `{issuer}/.well-known/openid-configuration`; everything else is read from there, so you don't configure individual endpoints.
2. **Client ID** and **Client Secret** — from an OIDC client you register at the provider. Leave the secret blank when editing later to keep the stored one.
3. **Button label** — the text on the sign-in button (e.g. "Sign in with Keycloak").
4. **Redirect URI** — register the value the page shows, `{your-origin}/api/auth/oidc/callback`, at your provider. It must match exactly, including scheme and port.

Then enable it. A first-time SSO login always lands as a **Viewer** with no server access — promote them and assign servers manually afterwards. This is deliberate: it means simply having an account at your identity provider never grants access to a server on its own.

***
v0.3, last edited 26.09.2026
