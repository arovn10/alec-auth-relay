# CLAUDE.md — alec-auth-relay

> Instructions for Claude Code when working **in this repo** (`arovn10/alec-auth-relay`).

## What this is

Three static HTML pages that act as public **OAuth redirect-URI relays for the ALEC desktop app**.

The problem they solve: Google and Microsoft OAuth apps require a stable, public HTTPS redirect URI, but the ALEC desktop app receives its callback on a **local server at `http://localhost:3001`**. So the provider redirects here first, and a one-line script bounces the browser to localhost, forwarding the query string untouched:

```js
window.location.replace('http://localhost:3001/auth/google/callback' + window.location.search);
```

That `window.location.search` carries `?code=...&state=...` (or `?error=...`) from the provider. **No token exchange happens here** — the authorization code is exchanged for tokens by the ALEC app on localhost. These pages never see a client secret and hold no state.

Note: despite the name similarity, this is **not** part of the `alec-mcp` remote MCP server (`alec-mcp.onrender.com`) — nothing in this code references it. This relay serves only the desktop app's Google/Microsoft sign-in.

## File layout (complete)

```
index.html                              # landing page: one-line description, no logic
auth/google/callback/index.html        # spinner UI → redirect to http://localhost:3001/auth/google/callback
auth/microsoft/callback/index.html     # spinner UI → redirect to http://localhost:3001/auth/microsoft/callback
```

The two callback pages are identical except for the localhost path. Directory-per-page (`.../callback/index.html`) exists so the redirect URI is a clean path with no `.html` suffix.

## Hosting / deployment

- No CNAME, no `.github/workflows`, no build step — this is a plain **GitHub Pages** repo, served from `main` at `https://arovn10.github.io/alec-auth-relay/`.
- Deploy = push to `main`. Pages picks it up in ~1 minute.
- The full redirect URIs registered with the providers are therefore:
  - `https://arovn10.github.io/alec-auth-relay/auth/google/callback/`
  - `https://arovn10.github.io/alec-auth-relay/auth/microsoft/callback/`

## Things that must stay in sync (change with care)

1. **`localhost:3001` and the `/auth/{provider}/callback` paths** — hardcoded in both callback pages. They must match the port and routes of the ALEC desktop app's local auth server. Changing either side alone breaks sign-in.
2. **The hosted URLs of these pages** — registered as authorized redirect URIs in the Google Cloud Console and Azure app registrations. Renaming/moving a directory here requires updating the provider console too.
3. **Query string pass-through** — always forward `window.location.search` verbatim. Don't parse, log, or drop params; `state` is the app's CSRF check.

Adding a provider = copy one callback dir, change the localhost path, register the new page URL with the provider.

## Testing

Static files — open locally or visit the Pages URL with a fake query, e.g. `.../auth/google/callback/?code=test&state=test`, and confirm the browser lands on `http://localhost:3001/auth/google/callback?code=test&state=test` (run the ALEC app, or just watch the address bar 404).

## Security

- **Everything in this repo is public by design** (GitHub Pages). That's fine: it contains no client IDs, no secrets, no tokens — only redirect plumbing.
- **Never add secrets, client secrets, or token-exchange logic here.** Token exchange belongs in the ALEC app. A secret committed here is instantly world-readable.
- Keep the pages dumb: no external scripts, no analytics, no storage of the auth code. The less this page does, the smaller the attack surface on the OAuth code in transit.
