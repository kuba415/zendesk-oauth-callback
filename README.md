# Zendesk App OAuth Callback

A single static page that completes the OAuth authorization-code flow for Zendesk apps.

## Why this exists

Zendesk OAuth requires a **pre-registered, stable redirect URL**. A callback page shipped
inside a Zendesk app can't be used: app asset paths contain a per-upload content hash, e.g.

```
https://1264575.apps.zdusercontent.com/1264575/assets/1786552801-4931c456f1b07.../callback.html
                                                      ^^^^^^^^^^^^^^^^^^^^^^^^ changes every upload
```

so any registered redirect URL breaks on the next app version. This page is the stable URL.

## What it does

Receives `?code=&state=` from Zendesk and relays them to the app window that opened it via
`postMessage`. It holds no secrets, makes no network calls, and stores nothing.

## Multi-tenant by design — deploy once, never again

The opener's origin is carried inside the `state` parameter (`<nonce>.<base64url(appOrigin)>`),
which Zendesk returns verbatim. So one deployment serves **every Zendesk account and every app
version**. You never redeploy this when the app changes.

## Security

- `postMessage` uses an exact `targetOrigin`, never `"*"`.
- The target origin must match `^https://[0-9]+\.apps\.zdusercontent\.com$` — so a hostile page
  can't open this callback and harvest an authorization code.
- The app independently verifies the `state` nonce it generated before exchanging the code.
- PKCE means no `client_secret` exists anywhere in the browser.

## Deploying

1. Create a **public** repo (GitHub Pages needs public on free accounts).
2. Commit `callback.html` at the repo root.
3. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. Wait ~1 minute, then confirm `https://<user>.github.io/<repo>/callback.html` loads.
   It should say it can't be visited directly — that's correct, it has no opener.
5. Register that exact URL as a **Redirect URL** on the Zendesk OAuth client
   (Admin Center → Apps and integrations → APIs → OAuth clients).
6. Put the same URL in the app's `oauthRedirectUri` setting, and the client's unique
   identifier in `oauthClientId`.

## Note

Do not rename the file or repo after registering — the redirect URL must match exactly.
