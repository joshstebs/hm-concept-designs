# OXMAN — interactive teardown

**Reviewed:** 2026-09-27 · **Live:** https://www.oxman.com/
**Why it matters:** Josh flagged it as "a cool interactive one." The surprise finding: its power is cinematic *restraint*, not exotic tech — scroll choreography + typography + world-class photography.

## First impression
Full-bleed photographic hero (greenhouse/lab scenes), a large thin white circle outline drawn over its center, tiny "OXMAN" wordmark top-left, five small nav links top-right. No headline, no CTA, no preloader, no cookie banner. Within ~10–15 seconds the hero begins a slow, almost imperceptible crossfade through 4+ photographic scenes — like a gallery slide projector. Timed, not mouse-driven.

## Interaction model
- **Scroll-driven scene crossfade:** scrolling ~400px crossfades the hero photo into a new scene while the circle outline scales up massively, blowing past the viewport edges like a portal — diving *through* the ring into the image.
- **Scroll-scrubbed text fill:** the giant headline "DESIGN THAT UNITES NATURE AND HUMANITY" starts as hollow outline type and fills solid word-by-word with scroll position — an "ink fill" that rewards slow scrolling.
- **Scroll-staged project modules:** each project section (COPRODUCTION / OZERO, COHABITATION / EDEN, COMMUNICATION / ALEF) pins in a rhythm — wide-tracked uppercase kicker, huge photo left, large serif question right ("Can buildings rewild ecosystems?"), underlined "Enter EDEN" link. Kickers fade out as sections scroll past.
- **Timed hero slideshow:** 4+ full-bleed photos crossfade automatically; no dots, no arrows — pure ambient motion.
- **Hover physics deliberately minimal:** simple link underlines; static project photos.
- **Notably absent:** no custom cursor, no WebGL/3D, no drag-to-reveal, no cursor-following elements, no scroll-jacking, no generative art, no mouse parallax.
- **Page transitions:** standard full document loads. Subpages use silent looping autoplay video as living texture.

## Navigation
Ultra-minimal persistent top bar (wordmark left, five links right, active underlined). Project discovery via the homepage scroll sequence ("Enter OZERO/EDEN/ALEF") and the /work index grouped under category headers. Editorial exhibition, not app.

## Visual system
Two type voices: (a) tall ultra-thin wide-spaced all-caps sans, often hollow outline, for giant display lines; (b) light literary serif for body/questions. Near-monochrome — black/white/warm paper; photography supplies all color. Hairline rules, circular motifs, fine-line technical diagrams. Motion signature: slow, cinematic, long gentle dissolves; nothing snaps or bounces.

## Steal-able ideas for trade businesses (wow-per-effort)
1. **Scroll-scrubbed outline-to-fill headline** — giant `-webkit-text-stroke` outline filled progressively via scroll (clip-path or per-word opacity). One CSS block + tiny JS. "BUILT TO LAST" paints itself as you scroll.
2. **Timed full-bleed photo crossfade hero** with a thin geometric overlay (ring/line-frame). CSS keyframes only. Instantly premium.
3. **Scroll-pinned before/after reveal** — sticky image pair, scroll-driven clip-path wipe. The single most persuasive pattern for transformation trades.
4. **Hollow-outline mega typography** as brand device — near-zero cost, makes a local site look like a design studio.
5. **Cursor-aware CTA glow** — radial-gradient follows the cursor on "Get a Free Quote" (~15 lines JS). Cheapest interactivity win.

## What not to copy
Abstract invented terminology that hides what the business sells; hover-only content; thin text over moving images without contrast testing; long pages that bury the contact action; autoplay/scroll choreography as the only way to access content.

## Sources
- https://www.oxman.com/ (+ /mission, /work, /projects/eden, /company)
- https://area17.com/clients/oxman (studio case study — original built on Laravel/Twill/Blade/SCSS; custom production system, NOT our default architecture)
- https://www.commarts.com/webpicks/oxman
