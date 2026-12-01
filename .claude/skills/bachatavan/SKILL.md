---
name: bachatavan
description: House rules and taste of BachataVan (bachata nights transport from Sagrada Família, Barcelona). Load before making ANY content for BachataVan — Instagram/TikTok videos, stories, Reels, flyers, captions, pages, the website, VIP passes — and before giving feedback on such content. Covers language, what is forbidden (prices, logo overlay), text placement, the black-and-gold look, the formats the owner approved, the weekly nights, the footage rules and the production workflow in this repo.
---

# BachataVan — house rules

BachataVan drives dancers from **Sagrada Família (Barcelona)** to the best bachata socials and back.
Slogan: **More than a ride. It's a community.** · Instagram: **@bachatavan_official** · Site: bachatavan.com (Vercel project `bachata-van`).
The owner speaks **French**: always answer them in French, simply. Content for clients is in **English** unless they ask otherwise.

These rules come from the owner's own corrections. They are orders, not suggestions. When the owner gives new feedback, apply it, then add a dated line to `video-studio/STYLE.md` → *Corrections retenues* and to the right section below.

## Never

- **Never show prices** (no "15 €", no early-bird price) in videos, stories, flyers or pages.
- **Never overlay the BachataVan plate logo** on videos (not at the top, not on the end card). The real plate held by people in a photo is fine. The name may appear as text (@bachatavan_official).
- **Never put text on faces.** Copy sits above heads (top band ≈ 300–760 px on 1080×1920) or on a seam/band that covers no face.
- **Never reuse the same shot or the same person** several times in one edit. If the footage is too thin, ask the owner for more rushes instead.
- **Never use shots with a face pressed against the lens**, blurry faces, or people looking at their phone.
- **Never invent facts** (dates, times, venues, addresses, numbers of dancers). Ask.
- **Never publish anything live** (website, socials) without the owner's explicit OK. Private previews are fine.
- Avoid cold looks (blue/violet palettes, plain dark cards with a coloured top bar, generic templates).

## Always

- **English** on content, short punchy lines that make people want to dance.
- **Warm or black & gold "VIP" look**: wine `#8E1B2E`, gold `#F2B544` (highlights `#FFE7A6`), cream `#FFF4E6`, warm black `#0B0705`/`#140A08`. Gold gradient on the key words.
- **Show the whole room**: wide shot of the floor, the DJ / stage, the show, then couples at mid distance. Variety of angles.
- **Centre** titles and text.
- **Strong call to action**, big and visible: "BOOK YOUR SEAT · LINK IN BIO".
- Keep the authentic footage: real rushes, no AI-generated faces. AI video (Google Flow / Veo, Higgsfield) only for things impossible to film (e.g. a cinematic plate/logo reveal), and the logo must stay exactly as uploaded (no car-brand emblem).
- Check every frame before delivering: text readable, no face covered, accents present (FAMÍLIA — gold `background-clip:text` crops accents unless the element gets `display:inline-block; padding-top; margin-top:-…`).

## Formats the owner approved

1. **Split story (favourite, 2026-11-29)** — `flyers/2026-11-29-split-story/`:
   top = group photo at Sagrada in front of the van (zoomed so the group fills the frame, whole duration);
   centre seam = **black brush-stroke band, gold edge lines, gold pin, tilted italic text** "FROM **SAGRADA FAMÍLIA** / TO THE DANCE FLOOR 🔥", gold brush underline; last 4 s the band becomes "**BOOK YOUR SEAT** / LINK IN BIO 🎟️";
   bottom = the dance floor (part 1) then the show (part 2), stabilised, smooth slow-motion at the end, real music of the night.
2. **Recap Reel** — several varied wide shots, one short English line per shot in the top band, warm grade, a sound effect on each transition, wine/black end card with the CTA.

Rejected: flashy coded logo animations, "departure board" website, purple/cold designs, Spanish copy by default, logo overlays, prices, repeating one shot.

## The weekly nights (confirm dates/times with the owner each time)

| Night | Where | Days | Notes |
|---|---|---|---|
| **Quechimba** | Terrassa (Av. del Vallès 115) | **every Friday & Sunday** | colour: emerald `#5FD3A0`; 2 rooms (bachatón & salsatón) |
| **ACM City** ("Bachata Elegance") | Carrer Can Pallarès 2, Cerdanyola del Vallès | Thursdays | colour: gold |
| **Manisero / Sala 7PK2** | Carrer de Sa Dragonera 4, Sant Quirze del Vallès | occasional (e.g. 32nd anniversary) | colour: ruby `#EE5A6E` |

Meeting point: **Sagrada Família**, be there 5 min early, look for the BachataVan plate.
Booking: WhatsApp bot (Make) → SumUp payment link → confirmation + loyalty card (6th ride free). Live schedule: the published Google Sheet read by bachatavan.com.
⚠️ Two WhatsApp numbers exist (+34 634 060 972 on the site, +34 603 190 476 on an old festival flyer) — ask which one before printing a number.

## Production workflow (this repo)

- Videos: `video-studio/` (read its `CLAUDE.md` + `STYLE.md`). Prepare a rush: `video-studio/scripts/prepare.sh <rush> <out.mp4>` (1080×1920, 30 fps, −14 LUFS).
- Build with **HyperFrames** (HTML + GSAP), one project folder per piece under `flyers/<date>-<name>/`; warm grade with `npx hyperframes media-treatment`; sound effects in `assets/sfx/`; check with `npx hyperframes snapshot` and look at the frames; render with `npx hyperframes render -q delivery` (long renders: run in background with a long timeout), then make the Instagram copy with ffmpeg (`-crf 23`, AAC 160k, `loudnorm=I=-14`).
- Open-source polish that works here: FFmpeg **vid.stab** stabilisation, `hqdn3d` denoise, `cas` sharpen, `minterpolate` smooth slow-motion (2–3 s only).
- Inspiration videos: `video-studio/scripts/inspirer.sh <link>` (Facebook/Instagram/TikTok); WeChat and iCloud links do not open from here — ask for the file.
- Heavy videos are git-ignored in `video-studio/`; flyer renders are committed (Instagram copy only, HQ ignored).
