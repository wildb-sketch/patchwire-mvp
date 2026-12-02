# Whassabi design and artwork history

## Current decision state

The user is exploring a redesign with AI. No final direction was approved and no render was implemented. Native production still uses the current launcher logo and the two existing web designs. Earlier user requests to preserve UI applied to reliability fixes; later redesign exploration explicitly allowed starting from zero.

## Constraints/preferences collected

- Ignore current design language, logo and colors when exploring fresh identities.
- Profile pictures will be arbitrary: human portraits, illustrations/anime, pets, landscapes and initials. Avoid coordinated monochrome avatars or portrait collage layouts that rely on predictable user content.
- Early editorial mockups were rejected as crowded and messy. Favor clarity and breathing room even in expressive art direction.
- Generic mainstream/corporate output was also rejected. User wants fun, memorable, visually punchy proposals and five truly different design series, not palette swaps.
- A mockup should be a functional live voice social app, not a podcast player: stages, listeners, mute intent, room chat and leave controls. Do not retain prerecorded playback/episode controls just because a visual reference is a podcast app.
- Use speaker/listener-specific controls: a user already on stage should not simultaneously have a Raise hand control.

## Explored references and iterations

1. Initial style research suggested expressive Material, soft minimal social UI, dark lounge and restrained neobrutalism. These are research, not accepted brand constraints.
2. A fresh-reference search included [ECHO editorial podcast concept](https://dribbble.com/shots/27391303-ECHO-Retro-Editorial-Podcast-App), [Airbuds designer work](https://thms.works/work/airbuds), [Cosmos](https://www.cosmos.so/), [DICE design](https://frida-ek.com/DICE-1), [Are.na](https://www.are.na/).
3. ECHO-inspired Whassabi Discovery/Live Room render: ivory paper, large black serif type, burnt orange/dusty blue and curated monochrome photo collage. The user flagged arbitrary profile pictures. A mixed-avatar revision was made; the user rejected the direction as too crowded/messy. Do not copy ECHO screens or treat this render as approved.
4. A cleaner teal/near-white render was generated as an alternative while the user supplied a different reference. It was not based on that new reference and was not selected.
5. User supplied [Podcast Mobile App reference](https://dribbble.com/shots/17716998-Podcast-Mobile-App). The page could not be loaded; the user uploaded its screenshot. The screenshot showed deep indigo surfaces, sky-blue controls, colorful square illustration covers, clean sans-serif type and some pink accents.
6. A fresh Whassabi render adapted that dark audio-app language into Discovery and Live Room: compact typography, two colorful cover cards, room rows, circular mixed avatars, restrained active-speaker ring, Unmute/audio-output/Leave. This was a concept, not an implementation. The user specifically liked the artwork and requested asset packs; this does not constitute approval to deploy the whole UI.
7. User then asked for a short standalone redesign prompt without stylistic direction, later revised it to request five fun/popping design series because generic results were boring.

## Latest reusable AI prompt (owner request)

> Design Whassabi, a voice-based social app with live audio rooms, speaker stages, room chat, private text and voice messages, friends, and profiles. Create 5 distinctly different design series, each showing discovery, a live room, messaging, and profile screens. Make them fun, expressive, memorable, and visually punchy. Avoid generic social-app templates and safe corporate styling. Give each series its own original visual identity and personality—not just different colors—so I can choose a direction.

The first neutral prompt also included onboarding. Add onboarding after selecting a direction if the owner wants the fuller flow; do not assume a new navigation scheme is approved.

## Artwork set A — 25 original illustrated covers

Flat/vector-style **raster** editorial illustrations with geometric shapes, soft light/shading and subtle texture. Themes: rooftop, vinyl, rainy window, café, forest camp, ocean, mountain lake, greenhouse, radio, stargazing, rocket, studio headphones, reading, painting, photography, notebook/tea, conversation corner, board games, kitchen, cat, bicycle, train, beach, reading nook and sailboat.

Exports: 25 PNG and WebP covers at 512×512; 160×160 WebP picker thumbnails; artworks.json; preview.jpg. No text or logos inside the covers. Preview numbers/captions are outside the artwork.

## Artwork set B — 12 anime lofi-cozy covers

User explicitly corrected an initial softer environmental approach to **anime style**. Final set uses original anime characters, cel shading and detailed cozy backgrounds, not the flat vector style. Themes: rainy-window reading, night train, tea/cat, piano, café sketchbook, sunset balcony, snowy cabin, record shop, lantern walk, midnight noodles, forest morning and rooftop stargazing. No existing characters/studio artwork was requested or used as an explicit source.

Exports: 12 PNG/WebP covers at 512×512, 160×160 WebP thumbnails, artworks.json and preview.jpg. IDs are prefixed anime-lofi to avoid collisions with the first set.

## Asset availability and integration gap

The downloadable handoff bundle contains `artwork/whassabi-show-artwork/`, `artwork/whassabi-anime-lofi-artwork/`, original high-resolution generation sheets and a source/export mapping. They are not part of the production repository's cover picker. Current COVERS arrays and both backend validators allow six numeric gradient selections. Extend the catalog in both clients and create/edit handlers in both servers; preserve old selections and use thumbnail loading appropriately.

Standalone original UI render PNG files are not in the recovered filesystem. Do not claim that they are editable Figma files or included screenshots. The written record and source reference links survive; exact past screens can be supplied from the user's chat if needed.

## Direction-specific recreation notes (optional, not approval)

- Editorial: warm ivory, black serif headings, orange/blue accents; consistent avatar circles and status outside pictures. Remove dependence on user-photo collages. Previous density was rejected.
- Calm alternative: cool near-white, muted teal, simple room rows and three-avatar stage. Unselected.
- Dark podcast-inspired: midnight indigo, subtle raised surfaces, sky-blue primary actions, restrained pink Leave/status details, original square cover illustrations, clean sans serif and generous whitespace. Use live-room controls rather than episode controls. Supports arbitrary full-color avatars.

No production CSS, routes, navigation, app icon, package identifier or native service behavior was changed by these design explorations. All actual shipped source changes are recorded in CLAUDE_HANDOFF.md.
