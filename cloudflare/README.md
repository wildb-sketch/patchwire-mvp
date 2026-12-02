# Patchwire on Cloudflare (free HTTPS address, always on)

This folder runs the whole app on Cloudflare's free plan: one Worker serves the website and a Durable Object runs the accounts, messages, voice-room signalling and live connections. Data is stored in the Durable Object's built-in SQLite database, so it survives restarts. You get an address like `https://patchwire.YOURNAME.workers.dev` with HTTPS (needed for the microphone).

Why a Worker and not Cloudflare Pages: Pages only serves static files and cannot host the live WebSocket server. A Worker with static assets gives the same free address from the same Cloudflare dashboard and can run everything.

## Deploy the current Whassabi installation

Use the existing **Deploy to Cloudflare** GitHub workflow (`.github/workflows/cloudflare.yml`). It verifies/provisions the private R2 backup bucket, generates ignored `wrangler.deploy.toml` with the BACKUPS binding and daily trigger, then deploys that configuration. The owner already configured deployment credentials; their values are not part of the repo.

```sh
gh workflow run cloudflare.yml --ref main
```

Wait for that run to succeed and check `/healthz`. A successful Android build or merge does not automatically deploy the Worker. **Do not run a bare production `wrangler deploy` using the base `wrangler.toml`: it omits the generated backup binding and schedule.** For local development, `npx wrangler dev` remains available. For the binding generation and private backup policy, read [OPERATIONS.md](../OPERATIONS.md).

Required GitHub Actions secrets are `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`; the token needs Workers deployment access and Account R2 Storage Edit. R2 must be enabled. Never put secret values in chat or commit them. Fresh installations must adapt names and provider permissions deliberately rather than blindly reusing the live account's bucket/configuration.

## Update later

Review/test the source, merge the intended revision, then dispatch the workflow above. Confirm the deployed revision, live assets and health. Keep Firebase, TURN, public origin, app-link fingerprints and backup bindings intact.

## Optional settings
- Translation: `npx wrangler secret put ANTHROPIC_API_KEY`
- Cloudflare TURN for strict networks: add Worker secrets `TURN_KEY_ID` and `TURN_KEY_API_TOKEN`. See [TURN setup and verification](TURN.md).
- Seat grace period: `ROOM_GRACE_MS` in `wrangler.toml` (default 45000)

## Try it on your computer first
```
npx wrangler dev
```
Opens a local copy at http://localhost:8787 with its own temporary database.

## Free plan limits (check Cloudflare's current pricing page)
- Durable Objects on the free plan: 100,000 requests per day, and incoming WebSocket messages count 20 to 1 toward that.
- An open WebSocket keeps the object running, and its running time counts toward a daily allowance. One always-on object fits, but heavy use can hit the limit. When a free limit is reached, requests fail until 00:00 UTC.
- 5 GB of storage.
- Everything runs in a single Durable Object. That is fine for testing and small groups. For many users you would split it up or move audio to a media server.
- Passwords use PBKDF2 here (the Node server uses scrypt), so accounts from the Node server's `data.json` do not carry over.
