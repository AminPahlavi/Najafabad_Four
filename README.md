# Najafabad Four — Standalone GitHub campaign

**Case update:** December 8, 2026. Sources: Iran International (Persian and English), Iran HRS, BC Iran. Public reporting describes four death sentences issued in a joint case, reportedly upheld by Branch 41 of the Supreme Court on November 1, 2026, and referred to Najafabad sentence enforcement on December 2, 2026. No execution date was independently confirmed as of the update.

## Upload to GitHub Pages

Upload `index.html` and the complete `assets/` folder to the root of a standalone GitHub repository. Select GitHub Pages deployment from the main branch/root. All image previews are **local PNG**, not externally hosted; the original four-person source image was converted from the user-supplied JPEG to PNG without cropping or editing the contents. Do not rename the referenced asset files. No build tooling or third-party scripts are required.

## Package contents

- 15 English human-rights campaign posters (`assets/poster_en_01.png` through `poster_en_15.png`)
- One Persian poster (`assets/poster_fa.png`)
- One user-supplied four-person source collage (`assets/original_user_collage.png`)
- 16 small PNG previews to improve mobile loading
- 1,500 unique English X texts in `assets/posts.js`
- Case information, sources, and source links within `index.html`
- `VALIDATION.json` with post-type and source-target counts

## Text counts and sourcing

| Type | Normal | Premium |
|---|---:|---:|
| Direct | 400 | 200 |
| Reply | 300 | 150 |
| Quote | 300 | 150 |
| Total | 1,000 | 500 |

- Replies total 450: 270 (60%) use List 1; 180 (40%) use List 2. For Normal, 180/120; for Premium, 90/60.
- Quotes total 450: all 450 use List 1.
- All texts have **all four full English names in the body** (not merely hashtags).
- All 1,500 messages are unique. All Normal Direct and Reply texts measure 271–280 Unicode code points; Normal Quotes remain within 280 using the conventional 23-character X URL equivalent.
- Replies and quotes are linked to the X status URLs supplied by the campaign organizer. Linking to a public post does not independently verify that post's content.

## Important notes

- External @mentions ask third parties to report, document, investigate, amplify, or apply public/diplomatic pressure. Legal demands are directed to the Islamic Republic's authorities, not to Iran or to external accounts.
- Case details may change; re-check reporting before using time-sensitive text.
- The poster art is AI-assisted illustration; only `original_user_collage.png` is the user-supplied image and is not independent verification of identity.
- The **standalone** package deliberately has no fixed red button returning to the master index.
- X Intent and copying depend on browser/X functionality. Local “used” tracking is browser-specific.

## Gallery and image-format fix (December 9, 2026)

All bundled images are **PNG**. The gallery uses 4:5 preview frames with `object-fit: contain` (letterboxing rather than cropping); the full-resolution source PNG is opened in the lightbox and downloaded using the image links. The original 4-person user collage has been re-encoded as PNG with no visual edits.

The bundled `assets/posts.js` includes the latest 500 Premium messages, each with the four name hashtags. The 1,000 Normal messages are unchanged.
