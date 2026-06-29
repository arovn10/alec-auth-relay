# CLAUDE.md — alec-auth-relay

> Instructions for Claude Code (and any AI agent) working **in this repo**.

## What this is

A tiny **static OAuth callback relay** for the ALEC desktop app. OAuth providers (Google, Microsoft) require a stable, public **HTTPS** redirect URI, but the ALEC backend listens on `http://localhost:3001`, which a provider can't redirect to. These static pages are that public redirect URI: they receive the provider's callback and immediately bounce the browser — query string intact — to the local ALEC backend.

There is **no server, no build, no dependencies, no runtime.** Three HTML files, ~13 lines of meaningful code. It is deployed as static hosting (Vercel) and registered as the redirect URI in the Google/Microsoft OAuth apps.

## The flow

```
Browser → Google/Microsoft consent
        → provider redirects to  https://<relay-host>/auth/<provider>/callback?code=…&state=…   (this repo)
        → page JS: window.location.replace('http://localhost:3001/auth/<provider>/callback' + window.location.search)
        → ALEC backend does the token exchange
```

The whole job of each callback page is to **preserve `window.location.search` and forward it to `localhost:3001`.** The backend validates `state` and exchanges the `code`; this relay holds no secrets and does no validation.

## Files

```
alec-auth-relay/
├── index.html                            # informational landing page
├── auth/google/callback/index.html       # → http://localhost:3001/auth/google/callback + search
└── auth/microsoft/callback/index.html     # → http://localhost:3001/auth/microsoft/callback + search
```

Each callback page is a styled "Connecting to ALEC…" spinner (dark theme: `#0b0c10` bg) plus a single inline `<script>` that calls `window.location.replace(...)`.

## How to change it

- **Add a provider** (e.g. Discord): create `auth/<provider>/callback/index.html`, copy an existing callback page, and change only the redirect path to `http://localhost:3001/auth/<provider>/callback`. Then register the relay URL as that provider's redirect URI.
- **The backend target is hardcoded** to `http://localhost:3001`. If the ALEC backend port/host ever changes, every callback page must be updated by hand — there is no config/env mechanism here.
- Keep `window.location.search` appended verbatim — dropping it breaks `state` validation and the `code` exchange.

## Hard rules

1. **No secrets.** This repo is (or may become) public — it's a provider redirect target. Never put client secrets, tokens, or `.env` here. Secrets live in the ALEC backend.
2. **Keep it static.** No `package.json`, no framework, no build step. If you find yourself wanting a server, that logic belongs in the ALEC backend, not here.
3. **Preserve query params** on every redirect.
4. **HTTPS in production.** OAuth redirect URIs must be HTTPS; the relay is served over HTTPS and forwards to the user's local `http://localhost:3001` (reachable because it's the same machine / via Tailscale).

## Deployment

Static hosting (Vercel — no config file needed; it auto-detects a static site). The deployed origin must exactly match the redirect URI registered in the Google and Microsoft OAuth app configs, including the `/auth/<provider>/callback` path.
