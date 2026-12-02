# Whassabi roadmap and open-work checklist

Handoff date: 2026-12-02. Status labels distinguish delivered implementation from uncompleted validation. This is a prioritized proposal consistent with the conversation, not a newly approved feature commitment.

## A. Current design exploration

- [ ] Generate/evaluate five substantially different, fun and visually punchy design series. Each must show discovery, live room, messaging and profile; not merely recolor a template.
- [ ] Get the owner's choice before implementing a broad redesign.
- [ ] Inventory existing screen states and preserve listener/speaker/host transitions, host handover, minimized room, room chat, DM/files/voice, friends, moderation and settings.
- [ ] Test mixed user-uploaded avatars (portraits, cartoons, pets, landscapes, initials). No dependence on monochrome filters or curated matching pictures.
- [ ] Integrate 37 cover assets with a backward-compatible catalog. Both clients use COVERS; both backend create/edit validators currently require an integer 0–5. Choose storage/IDs, migrate old selections safely, and update both clients and both backends/tests.
- [ ] Validate responsive phone/tablet layouts, readable text/contrast, large controls, keyboard/safe-area behavior and reduced-motion behavior.
- [ ] Keep audio callbacks/bridge/lifecycle intact while replacing presentation code. Retain both current designs until an explicit migration decision.

## B. Android validation — user postponed extensive tests

- [ ] Samsung Note 10+ Android 12: repeated room joins, stage acceptance/demotion without re-entry, microphone permission deny/grant/retry.
- [ ] Earbuds connected before startup, connected mid-room, unplugged, reconnected; watch alone and watch plus earbuds. Verify actual transmitted headset/phone microphone, not only a selected output label.
- [ ] Fallback to loudspeaker, never quiet call earpiece; Automatic versus pinned speaker selection; Nearby devices denial/grant.
- [ ] Muted/unmuted headset transitions preserve user intent; listener output changes never acquire a microphone.
- [ ] Screen locked 10+ minutes, other apps for 2+ minutes, battery saver and Wi-Fi/mobile handover. Test both actual speech directions and room membership.
- [ ] Hardware volume buttons with app open (user confirmed working after PR #21); repeat in background/locked state, which remains OS-controlled.
- [ ] Foreground notification Mute/Unmute/Leave; social notification interactions while voice continues; Samsung/Huawei icon layout.
- [ ] Swipe-away versus force-stop versus simple Home; task dismissal cleanup without room-wide misleading errors.
- [ ] Notification-tap and HTTPS room links with app open/closed/signed out, host already in another room, ended/private/banned rooms.
- [ ] File chooser/save/cancel and 60-second voice messages during an ongoing room.

## C. Email activation — configured missing at handoff

- [ ] Owner obtains/chooses domain; owner can register a Resend account using Gmail, but cannot use an unverified personal gmail.com address as the Resend sender.
- [ ] Add domain to Resend; add the provider-specified DNS records at the domain's actual DNS host. DNS need not be Cloudflare if hosted elsewhere.
- [ ] Owner adds private RESEND_API_KEY and MAIL_FROM to the Worker; retain PUBLIC_ORIGIN and deploy with the existing workflow.
- [ ] Test password reset and verification end to end using controlled test accounts/inboxes; validate expiry, single use, resends, unknown-address generic response, session revocation and actual inbox/spam delivery.
- [ ] Check authenticated emailAvailable and X-Mail health after deploy. Configuration presence alone is not delivery proof.
- [ ] Review provider quotas/costs before beta. No Gmail SMTP/OAuth branch, app password or connection was implemented.

## D. Operations and release readiness

- [ ] Owner confirms OPS_TOKEN access and private custody; anonymous 401 is only an access-control check.
- [ ] Submit/review a controlled report and mark reviewed/dismissed; no report emails exist by default.
- [ ] List backups and perform a non-destructive recovery inspection through the dashboard. No live restore without explicit owner authorization and a rollback plan.
- [ ] Verify GitHub monitoring alerts reach the owner; schedules are best effort. Review R2/Worker/TURN/FCM/email usage and provider billing.
- [ ] Define and implement account deletion/data-retention handling; conversation clearing is insufficient. Identify backup-retention treatment and any required public deletion request page.
- [ ] Privacy policy, terms, content reporting/moderation procedure, store content rating, Data safety declarations and mic/FGS/background-permission explanations.
- [ ] Security review: auth/session lifecycle, abuse/rate limits, attachment/privacy boundaries, secret handling and threat model. Existing tests are not a formal security audit.
- [ ] Separate managed release signing, store signing/app links, versionCode/versionName strategy and signed AAB. Preserve debug signing for existing testers.
- [ ] Controlled closed beta with a small tester group; collect real-device issues before public rollout.

## E. Later product decisions

- [ ] Larger rooms need a deliberate SFU/scaling design; current capacity is 8 total participants and mesh links grow quadratically.
- [ ] Revisit one Durable Object and media-storage scaling with usage/cost evidence.
- [ ] iOS/APNs and browser/PWA push remain outside implemented scope.
- [ ] Rooms are not recorded; do not advertise recording/transcription or AI translation as active features. The translation endpoint is unused scaffolding.
- [ ] Moments/sample content requires product decisions; avoid promising it as a finished social feature.

## Definition of done for a future change

Relevant source plus both backend/client implementations updated, existing targeted regression checks pass, APK/web rollout coordinated where needed, stable signing verified for Android delivery, user-visible behavior documented, and remaining device/provider limits stated honestly. Do not mark a hardware issue resolved solely from unit/browser tests.
