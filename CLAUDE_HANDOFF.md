# Whassabi — Claude project handoff

Prepared 2026-12-02 (Europe/Istanbul). Read this before changing the application.

## 1. Current checkpoint

- Product: **Whassabi**, formerly **Patchwire**. Repository, infrastructure names and package identifiers retain Patchwire names intentionally.
- Repository: https://github.com/wildb-sketch/patchwire-mvp
- Production code checkpoint: `e56d6ca00590a219df11fb6bc1bf14c6762734b0` (PR #21). The handoff documentation is a later documentation-only change.
- Live app: https://patchwire.whassabi.workers.dev ; Android opens `/neon` by default.
- Android package: `com.patchwire.app`; Capacitor appName: Whassabi; Android user agent suffix: PatchwireApp.
- Working tree was clean before this handoff. Remote main matched the checkpoint and there were no open PRs when inspected.
- Latest user confirmation: volume buttons and notification-icon update “works.” The user deferred extensive device testing and will report remaining issues.
- Current focus shifted to **redesign exploration**, not a released redesign. No redesign has been implemented or approved as final.
- Email recovery exists in code but is **not activated**. The user considered Gmail, explicitly abandoned that idea, and discussed Resend. No Gmail implementation/configuration was made.

### Fresh read-only observations

On the handoff date, `/healthz` returned HTTP 200 and `ok`, with `X-Backup: healthy`, `X-Push: configured`, `X-Mail: missing`, `X-Voice-Relay: configured`, `X-Voice-Relay-Provider: cloudflare`. These report availability/configuration, not physical phone delivery or audible speech.

Latest observed monitor run: [46898343833](https://github.com/wildb-sketch/patchwire-mvp/actions/runs/46898343833), successful December 2, using the production checkpoint. Schedules can be delayed; configured every 30 minutes does not guarantee that frequency. The operator API rejected an anonymous request with 401; this alone does not establish that OPS_TOKEN is configured or that the owner can sign in. GitHub's secret-list endpoint returned 403, so current secret names/values could not be independently enumerated. Do not interpret that as a deployment failure.

The existing Node test suite was rerun during handoff: **160 passed, zero failures**. No new live accounts, test emails, pushes, database restores or physical device tests were performed for the handoff. Native/browser/Worker test counts below refer to the last full implementation CI run.

## 2. What the app does today

- Accounts, unique usernames, profiles/photos, search, following/followers and friend requests.
- Discovery, topic filters, feed/history, room creation/editing, artwork choice and followers-only access.
- Live voice rooms: **8 total participants**, including listeners, not 8 speakers plus unlimited listeners. WebRTC mesh; the backend relays signaling, not ordinary audio. TURN is a fallback relay, not an SFU.
- Host/co-host/speaker roles, stage invitations, listener acceptance, raised hands, audience, mute, room chat/reactions, minimization and deliberate leave/end/handover.
- Host removal intentionally prevents re-entry and hides that room for its remaining lifetime. Keep this policy; the user explicitly chose it.
- Private text and up-to-60-second voice messages, room invitations, private chat/message pins, favorites, clear/delete conversation views, attachments and Android Save as.
- Chat clearing/deletion affects the requesting account's visibility; it is not global message erasure or account deletion.
- Android foreground voice service, room notification Mute/Unmute/Leave, background lifecycle protection and swipe-away cleanup.
- Android FCM notifications for messages/files/voice messages, friend requests and explicit room invitations; verified HTTPS room links with browser fallback and sign-in continuation.
- Blocking/reporting, operator report review, rate limits, private backups and monitoring.
- Password-reset and email-verification APIs/pages, currently gated by missing sender configuration.

## 3. Architecture and source of truth

| Area | Files / responsibility |
| --- | --- |
| Web UI | `public/index.html` and `public/neon.html`: two full standalone designs with duplicated app logic. Functional fixes must cover both. |
| Voice transport | `public/room-audio.js`: negotiation queue, offer ownership, ICE recovery, sender/transceiver continuity. |
| Background signaling | `public/room-heartbeat.js`: liveness tolerates suspended timers before declaring a dead socket. |
| Navigation / push / chat | `public/app-navigation.js`, `push-client.js`, `chat-tools.js`, `notices.js`. |
| Local audio report | `public/room-diagnostics.js`: explicit local collection, bounded reads, sanitized fields, visible report with copy/select fallback. |
| Production backend | `cloudflare/src/worker.js`: Worker entry plus one SQLite-backed Hub Durable Object. `backup-source.js` snapshots data. |
| Local alternative | `server.js`: Node HTTP/WebSocket backend, JSON storage and filesystem media/backups. Keep backend behaviors aligned. |
| Shared backend logic | `lib/accounts.js`, `security.js`, `turn.js`, `push.js`, `links.js`, `chats.js`, `files.js`, `safety.js`, `backups.js`, `node-backups.js`, `operations.js`, `ops-api.js`. |
| Android source | **`mobile/android-src/` is authoritative.** `mobile/android/` is generated/ignored and overwritten by preparation. |
| Android bridge | `MainActivity.java`, standalone registered `RoomPlugin.java`, RoomService, audio route/Bluetooth/status/diagnostics/volume classes. |
| Native integrations | PushPlugin/PushStore/WhassabiMessagingService, NavigationPlugin/NavigationTarget, FilesPlugin. |
| Generation | `mobile/scripts/prepare-android.js` and `patch-manifest.js` copy Java/resources/tests, patch manifest/dependencies and retain logo/signing behavior. |
| APK launcher | `mobile/www/` and `capacitor.config.json`; production UI is hosted remotely, not copied into this launcher. |

Cloudflare persistence and Node are not interchangeable database formats. Worker passwords use PBKDF2; Node uses scrypt. Do not migrate users by copying Node data.json into a Durable Object. Accounts/messages/media persist; live rooms and peer connections are ephemeral. One Hub is an MVP scaling constraint.

## 4. Completed engineering work and history

All rows below are merged. Follow repository history for exact implementation; do not replay old patches.

| PR | Completed work |
| --- | --- |
| [1](https://github.com/wildb-sketch/patchwire-mvp/pull/1) | Correct Capacitor registration/nativePromise bridge; microphone runtime permissions; acknowledged foreground service; notification controls wired to actual mic/room; CPU/Wi-Fi locks; serialized/stale capture cleanup. |
| [2](https://github.com/wildb-sketch/patchwire-mvp/pull/2) | Native swipe-away leave request, scoped leases, bounded cleanup; distinguish a departed peer from the remaining user's own network failure. |
| [3](https://github.com/wildb-sketch/patchwire-mvp/pull/3) | Automatic voice recovery during negotiation failure and Wi-Fi/mobile handover, fresh ICE settings, keep tracks/peers where possible. |
| [4](https://github.com/wildb-sketch/patchwire-mvp/pull/4) | Elect offer owner to avoid simultaneous rollback/candidate stalls. |
| [5](https://github.com/wildb-sketch/patchwire-mvp/pull/5) | Audio focus must not change the user's mic mute intent; suspended-background timers must not cause false disconnects; defensive WebView lifecycle handling. |
| [6](https://github.com/wildb-sketch/patchwire-mvp/pull/6) | Cloudflare-issued short-lived TURN credentials, server-only master token, caching/rate limits. |
| [7](https://github.com/wildb-sketch/patchwire-mvp/pull/7) | Workers-compatible fetch redirect behavior, real runtime regression tests. |
| [8](https://github.com/wildb-sketch/patchwire-mvp/pull/8) | Actual RTP/relay checks and opt-in live diagnostic workflow. |
| [10](https://github.com/wildb-sketch/patchwire-mvp/pull/10) | Android push, room invite links, stable test signing and account-bound native navigation. |
| [11](https://github.com/wildb-sketch/patchwire-mvp/pull/11) | Repeated push notifications work after first delivery/dismissal/service recreation. User confirmed working. |
| [12](https://github.com/wildb-sketch/patchwire-mvp/pull/12) | Compact/deduplicated in-app notices, account recovery scaffolding, blocking/reports, operations, private backups and monitoring. |
| [13](https://github.com/wildb-sketch/patchwire-mvp/pull/13) | Chat/message pins, favorites, private clear/delete, file sharing/saving, friend-request push. |
| [14–18](https://github.com/wildb-sketch/patchwire-mvp/pull/18) | Iterative headset routing fixes; several early versions failed on hardware. Modern vs legacy routing, actual input diagnostics, stale HFP/watch exclusion, immediate stage rendering, clearer persistent room-ban messaging, speaker preference and stable capture generations. These are implementation work, not proof that every Bluetooth combination now works. |
| [19](https://github.com/wildb-sketch/patchwire-mvp/pull/19) | Android 12/12L speakerphone compatibility route; physical speaker lookup during stale HFP inventory; restore standard mic automatic gain control; local audio reports. |
| [20](https://github.com/wildb-sketch/patchwire-mvp/pull/20) | Display report even when WebView clipboard fails; manual selection/retry; bounded collection; include mute intent and role. |
| [21](https://github.com/wildb-sketch/patchwire-mvp/pull/21) | Hardware volume keys explicitly adjust media volume while an active-room Activity has focus; preserve system handling for calls/ringing/outside rooms; branded small and large notification icons. User confirmed this update works. |

## 5. Android findings: do not lose this context

Primary affected phone: **Samsung Note 10+ SM-N975F, Android 12 / SDK 31**. A paired watch was present during some Bluetooth failures. Nearby devices permission was allowed. Earbud model was never provided. Other device: **Huawei TGR-W09 tablet, Android 12 / SDK 31**. Observed WebViews: Samsung 157.0.8103.51; Huawei package 114.0.5.302 / Chrome UA 114.0.5735.196.

- The original background mic stopped after about 30–40 seconds. After fixes, the user explicitly confirmed 10 minutes of locked-screen transmission. Later other-app/network cases needed additional fixes; extensive final device testing remains deferred.
- Ordinary backgrounding/screen locking must keep audio; swiping the task away deliberately releases the room. Process death/offline cleanup can still use the 45-second server grace fallback. Do not promise native recreation of dead WebView peers.
- A Bluetooth failure must fall back to the **loudspeaker**, never the quiet call earpiece. The user explicitly clarified this terminology.
- Android 12/12L phone output uses speakerphone compatibility control; Android 13+ phone output and modern headset routes use setCommunicationDevice. Older Android retains legacy SCO. Do not casually mix modern Bluetooth routing and legacy SCO control.
- Automatic HFP selection filters connected-profile metadata and identified watches. A pinned Phone loudspeaker preference intentionally prevents automatic Bluetooth switching on that device.
- Output selection is not proof of the recording input. The hardware panel reports actual recording input when Android exposes it and otherwise leaves it unverified.
- Reasserting the same speaker route must not repeatedly advance mic generations or recreate capture. Manual mute survives recovery/device changes.
- A phone report with capture.enabled=false was initially misinterpreted; the user then confirmed **they were intentionally muted**. It is not evidence of an unexplained automatic mute bug.
- A tablet report showed live unmuted capture, AGC/echo cancellation/noise suppression true, 16 kHz mono and outbound packets. 16 kHz is not inherently an error. Zero inbound packets in that tablet snapshot did not explain outgoing loudness and must not be called a confirmed transport outage.
- The user found the low received volume's practical cause: Samsung hardware buttons changed another stream, but raising **Media volume in settings** made Whassabi louder. Earlier advice to raise call volume was wrong for this playback path. PR #21 handles media explicitly in MainActivity.dispatchKeyEvent. Background/lock-screen volume remains Android-controlled and unverified.
- Generic microphone notification icon on Samsung came from RoomService.setSmallIcon; Huawei emphasized launcher artwork. PR #21 supplies a monochrome Whassabi small icon and color large icon. Platform tint/layout still varies.
- Latest native report identifier: **android-media-volume-1**.
- Do not add fixed gain boosts to solve a receiver-volume mismatch. Standard WebRTC AGC is now enabled in both clients.

## 6. Delivered APK, signing and builds

Latest public test APK: https://github.com/wildb-sketch/patchwire-mvp/raw/refs/heads/android-test-download-20261117/whassabi-volume-buttons-fix.apk

- APK SHA-256: `ecde0428999cc3bb2a5020d65a7e9715c609207c9a010f1938062f0120dd29dc` (rechecked from the retained download worktree during handoff).
- Download branch: `android-test-download-20261117`, publication commit `7bac7a5`.
- Tested PR head: `71007225c3c997f3f5cae9a14cdefeac8011bab6`; its source tree matched the merged production checkpoint.
- CI: [44686928307](https://github.com/wildb-sketch/patchwire-mvp/actions/runs/44686928307), main CI [44687914614](https://github.com/wildb-sketch/patchwire-mvp/actions/runs/44687914614), deployment [44687944214](https://github.com/wildb-sketch/patchwire-mvp/actions/runs/44687944214), all successful.
- Last full implementation validation: **160 Node tests, 5 Worker runtime tests, 10 browser/WebRTC tests, 63 Android tests**, assembleDebug and lintDebug. These are that revision's counts, not a promise that a future changed test suite has identical counts.
- Public test signing certificate SHA-256: `2D:6F:D1:A4:05:CF:B6:D7:8F:1C:51:0F:D5:E0:AC:3F:F2:C3:95:42:DF:65:7E:B5:E8:FA:AA:3E:E8:3A:32:67`.
- Keep the existing private keystore through GitHub secret ANDROID_DEBUG_KEYSTORE_BASE64. Replacing it breaks in-place APK updates and app-link association. Do not include it in this handoff bundle or repo.
- This remains a **debug test APK**, not a signed Play Store production release. Release signing/versioning/store preparation is pending.

Commands (Node 22 recommended; root minimum Node 20):

```sh
npm ci
npm test
npm ci --prefix cloudflare
npm run test:worker
npx playwright install --with-deps chromium
npm run test:webrtc
npm ci --prefix mobile
npm --prefix mobile run prepare-android
npm --prefix mobile run apk
cd mobile/android
./gradlew lintDebug testDebugUnitTest
```

Native build requires JDK 17 and Android SDK 34. CI reproduces this. For a local update APK, restore the owner's persistent key privately and set WHASSABI_DEBUG_KEYSTORE. Never substitute an unverified local debug-signed APK for the delivered identity. Existing Cloud-only JDK/SDK/browser/cache paths are convenience state, not portable project requirements.

## 7. Deployment, external services and confidential configuration

**Use .github/workflows/cloudflare.yml for the current live deployment.** It runs cloudflare/scripts/prepare-deployment.cjs, verifies private R2 storage, generates ignored wrangler.deploy.toml with BACKUPS and the daily trigger, then deploys it. A bare deploy of base wrangler.toml can omit backup bindings/cron. Do not use old fresh-project instructions against production. Workflow dispatch is manual; Android CI on main does not automatically deploy the Worker.

| Location | Name | Purpose / observed state |
| --- | --- | --- |
| Worker secrets | TURN_KEY_ID, TURN_KEY_API_TOKEN | Cloudflare Realtime TURN master configuration; health configured. Browser gets only temporary credentials. |
| Worker secret | FCM_SERVICE_ACCOUNT | Private Google service-account JSON for FCM HTTP v1; push health configured. |
| Worker vars | FCM_PROJECT_ID | patchwire-c4a0c. Root google-services.json is client config, not this private sender credential. |
| Worker var | ANDROID_APP_LINK_SHA256 | Public signing fingerprint(s). Actual assetlinks.json is served dynamically. |
| Worker secret | OPS_TOKEN | Separate admin authentication. Owner access/configuration needs confirmation, not inferred from anonymous 401. |
| Worker secret / var | RESEND_API_KEY / MAIL_FROM | Missing email activation. PUBLIC_ORIGIN already identifies the HTTPS app origin. |
| GitHub Actions secrets | CLOUDFLARE_API_TOKEN, CLOUDFLARE_ACCOUNT_ID | Deployment; token needs current Workers permissions plus Account R2 Storage Edit. |
| GitHub Actions secret | ANDROID_DEBUG_KEYSTORE_BASE64 | Stable private test signing identity. |
| Optional | ANTHROPIC_API_KEY | Existing unused translation endpoint; not a required current feature. |

Never paste secrets into Claude/chat/issues/commits. Configure them directly in the provider's secret UI or a private CLI prompt. Claude needs its own authorized repository/service access; this session's GH_TOKEN/connector authorization is not transferable. A public repo clone is not access to Cloudflare, Firebase, signing keys or operator permissions.

Backups: private bucket **patchwire-private-backups**, binding BACKUPS, scheduled 03:00 UTC / 06:00 Türkiye, retain latest 14 complete snapshots. Owner must retain billing/access. Snapshots include persistent app/media data and exclude sessions, push registrations, account reset tokens, secrets and live rooms. Restore defaults to a dry-run check; applying a restore is destructive, logs out users and replaces data. Do not perform a live restore during onboarding. Use OPS_TOKEN-protected /ops.html for reports and recovery checks after owner access is confirmed.

Reports are stored privately in the backend and reviewed in the operator dashboard; they are not automatically emailed to the owner or other users. Monitoring exposes sanitized categories/statuses, not user content/provider bodies. Live diagnostics that create an account or send notifications are not equivalent to read-only health checks; obtain a clearly scoped test recipient/session before using them.

## 8. Pending work and agreed roadmap

See [HANDOFF_ROADMAP.md](HANDOFF_ROADMAP.md) for priorities and acceptance criteria. Main items:

1. Preserve the working voice stack and complete the user-deferred physical device matrix when the user is ready. Bluetooth/watch/hot-plug and locked/background volume are not conclusively closed.
2. Select an original redesign direction. Current request is an AI prompt for **five genuinely distinct fun, expressive design series**, not five recolors. Do not infer a final approved visual design from earlier renders.
3. Activate Resend after the owner obtains a domain: verify sender DNS, add RESEND_API_KEY and MAIL_FROM, deploy and test reset/verification with controlled accounts. Gmail was abandoned; no Gmail support is installed.
4. Integrate the **37 generated covers** only when implementing the picker: both clients and both servers currently allow **six numeric gradient covers**. Adding asset files alone does not expose them. Define stable IDs/backward compatibility and extend both validators/tests.
5. Confirm owner operator access; test report review, backup dry-run, alerts and operational limits.
6. Review/implement account deletion and retention policy; no complete account-deletion endpoint/flow was found. Chat delete is not this feature. Prepare privacy policy, terms, store data disclosures, background-mic/foreground-service justification and permissions review.
7. Signed release/AAB, versioning, controlled beta, feedback-driven fixes, then store launch. iOS/APNs, browser push, larger-room SFU architecture and production scaling are future decisions, not completed features.

No new purchase, account credential, design approval or real device results can be invented by Claude. The next best action is to review this checkpoint, then continue the owner's chosen design work while preserving working behaviors.

## 9. Design and artwork transfer

Read [DESIGN_HISTORY.md](DESIGN_HISTORY.md). The complete downloadable handoff additionally contains two asset folders with 25 editorial/flat illustrations and 12 anime lofi-cozy illustrations: 512×512 PNG/WebP, 160×160 thumbnails, JSON manifest and labeled contact sheets. These assets are **not committed to the app and not live in its artwork picker**.

Original generation sheets are included separately with a mapping to exported covers. These are raster AI-generated images, not editable SVGs. Final flat and anime sets are distinct; an intermediate atmospheric/non-anime lofi attempt was superseded and is not a selected asset set.

Earlier UI mockups existed as chat renders. Their standalone source image files are not present in the recovered generated_images folder. The handoff supplies written history, reference links and recreation prompts, rather than claiming missing original mockups are included. The user can provide screenshots from the conversation if exact historical renders are needed. No Figma file, editable design system or production redesign exists.

## 10. Collaboration preferences and guardrails

- User prefers short, direct explanations, concrete changes and downloadable deliverables. Give setup one step at a time when requested.
- Do not keep asking for approval for already-authorized reversible work. Historical permission to merge needed project fixes exists, but the receiving tool's own access rules and new destructive/financial actions still apply.
- Do not ask for credentials in chat. Never change a live database, rotate a signing key, deploy a redesign or buy a domain merely as part of this handoff.
- Keep working features/UI intact during reliability fixes. Distinguish a mockup from an implemented feature and a green synthetic test from a confirmed physical device result.
- Design work starts from zero if requested: current logo/colors are not constraints. Mixed real-world avatars must work without filters or coordinated photography. Avoid crowded/messy interfaces and generic corporate social templates.
- Maintain both web designs until explicitly replacing/migrating one. Preserve native bridge, stages, mute intent, safety rules, navigation, push, file pickers and recovery flows through a redesign.
- For Android bugs, collect the phone model/Android/WebView, active input/output, user mute/role and both directions' RTP/audio/volume evidence before adding gain, timeout or route changes.
- Never expose private signing/operations files that may remain elsewhere in an old workspace. Handoff archives are allowlisted source/docs/artwork/APK, not a blanket copy of /workspace.

## 11. First actions for Claude

1. Read this file, DESIGN_HISTORY.md, HANDOFF_ROADMAP.md and HANDOFF_DOCUMENTS.md.
2. Verify remote main, worktree and provider access before editing; do not assume an old Cloud workspace or credentials will follow you.
3. Use GitHub main as current authority; the included source snapshot is frozen at the handoff checkpoint plus documentation changes.
4. Run the relevant existing tests for a proposed change; do not repeat the whole Android build merely to read the handoff.
5. Tell the owner the verified status and proceed with the chosen next work. The newest design request/prompt is recorded in DESIGN_HISTORY.md; email remains a setup dependency, not a completed task.
