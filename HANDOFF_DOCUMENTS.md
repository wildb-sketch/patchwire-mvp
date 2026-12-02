# Handoff document and asset index

Read in this order:

1. [CLAUDE_HANDOFF.md](CLAUDE_HANDOFF.md) — checkpoint, completed work/PRs, architecture, deployment, services, evidence, limits and takeover instructions.
2. [HANDOFF_ROADMAP.md](HANDOFF_ROADMAP.md) — pending setup, deferred validation, redesign integration, beta and release checklist.
3. [DESIGN_HISTORY.md](DESIGN_HISTORY.md) — user preferences, rejected/unselected concepts, references, latest five-series AI prompt and 37 generated covers.
4. [README.md](README.md) — product overview and Node development entry point. Historical branding/hosting examples elsewhere in the repo are not current production state.

## Existing project documentation (all included in the source snapshot)

| Document | Purpose / caveat |
| --- | --- |
| [cloudflare/README.md](cloudflare/README.md) | Cloudflare layout and current backup-safe deployment workflow. Current deployment advice was corrected during handoff. |
| [cloudflare/TURN.md](cloudflare/TURN.md) | Provider setup, temporary credentials, sanitized errors, relay-only RTP test and limits. |
| [mobile/README.md](mobile/README.md) | Capacitor preparation and local/CI APK builds, logo sources. Some first-install launcher wording is historical; capacitor.config.json's server URL is authoritative. |
| [mobile/ANDROID-VOICE-TESTING.md](mobile/ANDROID-VOICE-TESTING.md) | Extensive native/room diagnosis, test matrix, volume keys, branding, headset/watch behavior, backgrounding and handover. Later sections retain historical test counts and diagnoses; use the handoff for the latest checkpoint. |
| [mobile/PUSH-AND-LINKS.md](mobile/PUSH-AND-LINKS.md) | FCM sender, signing identity, verified links, account binding, notification lifecycle and real-device checks. Setup instructions do not mean those activated services are still pending. |
| [OPERATIONS.md](OPERATIONS.md) | Resend/email, security/safety/reporting, admin dashboard, private backups/restores, monitoring, validation limits. |
| [CHAT-TOOLS.md](CHAT-TOOLS.md) | Chat deletion semantics, pins/favorites, attachments, save picker, friend request notifications and reports destination. |

## Build/configuration documents

`package.json`, `mobile/package.json`, `cloudflare/package.json` and their lockfiles; `mobile/capacitor.config.json`; `cloudflare/wrangler.toml`; all three `.github/workflows/*.yml`; manifest/prepare/signing scripts; `public/_headers`, web manifest and service worker; root Dockerfile/legacy hosting files if tracked. The source snapshot also includes the complete tests and production source, not only Markdown documentation.

`google-services.json` is checked-in Android client configuration. It identifies the Firebase project/app and is included because builds need it. It is not a private service-account JSON or sender key. Actual credentials remain in provider secret storage.

## Downloadable handoff layout

- `START_HERE.txt` and `CLAUDE_START_PROMPT.txt` — upload/use instructions.
- `source/` — allowlisted Git-tracked source at the handoff docs commit, including every project document and test. No Git history, dependency caches or generated Android project.
- `artwork/whassabi-show-artwork/` — 25 flat/editorial covers with PNG, WebP, thumbnails, JSON manifest and preview.
- `artwork/whassabi-anime-lofi-artwork/` — 12 anime lofi-cozy covers in the same formats.
- `evidence/checkpoint.json` — sanitized verification results and original-sheet mapping.
- `SHA256SUMS` — checksums for the bundle contents.
- A separate optional `whassabi-artwork-originals.zip` preserves 10 high-resolution source sheets (24+1 flat covers and 12 anime covers) and their mapping. Rejected intermediate lofi generations are not selected deliverables.

The native APK stays downloadable from the public test-download branch; its URL and digest are in CLAUDE_HANDOFF.md. Original UI mockup image files are unavailable in the recovered workspace; written design history/reference links/recreation notes are included. There is no editable Figma project to transfer.

## Explicit exclusions / owner-held items

No account database, private user media, backups, account sessions, ops token, signing keystore/base64, Firebase sender service-account key, TURN master token, email API key, local .env, CLI/GitHub credentials, private work logs, uploaded user screen recordings or whole chat export is included. Their existence or old workspace paths do not authorize copying them into a portable archive. Owner must provision access to GitHub, Cloudflare, Firebase and Resend separately.

The source history remains on GitHub; PRs and exact verification runs are linked in the handoff. Local standalone asset files must be uploaded with the handoff if Claude cannot access this workspace.
