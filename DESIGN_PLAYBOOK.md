# Concept Site Design Playbook

**For:** any agent building Harbour & Main concept websites for local trade businesses
(plumbers, electricians, HVAC, cleaners, auto repair, auto detailing).
**Why it exists:** the owner reviewed award-level sites and wants our concepts to match their
visual appeal, motion, and interactivity — adapted to small local businesses.
**Source teardowns (Sept 27, 2026):** Audemars Piguet, ClickUp, NCOA, Lovable's 2026 trends
article, IMPACT's 14 award-winning sites, OXMAN, Ollivere, Chartogne-Taillet, Firewatch,
Bruno Simon, Superlist, Marcel, and r/web_design's most-loved thread. **Oct 2026 interactive
scan:** UMT (Atomicdust), Moto Finance (Properly Studio), Realevate (Or Halevi + MAKETHECUT®),
Butter (ToyFight®). Full notes in `teardowns/`.

**Golden rule:** every concept page must feel *designed*, not templated. Fewer elements,
each doing one job. One strong photo beats a slider. Motion must be purposeful —
it guides the eye toward the call button, never decoration for its own sake.

---

## 1. The 12 patterns to use

### P1 — One idea per screen, full-bleed visual
*Seen: Audemars Piguet, Opus Grows, Leica.*
Each section gets ~one viewport: a single full-bleed photo or video, a short stacked
headline bottom-left, generous whitespace. Restraint reads as confidence and quality.
**Trade example:** full-viewport photo of a finished bathroom reno with "A NEW STANDARD /
IN HOME / COMFORT". Use the business's best real job photo, never stock.

### P2 — Number-led hero (color block, no photo needed)
*Seen: NCOA ("100 Million Happier, Healthier Birthdays").*
A full-bleed brand-color hero with one giant serif number-headline and a single pill CTA.
The number IS the credibility — perfect for businesses with thin photo assets.
**Trade example:** deep-teal block, "1,200 Boilers Fixed Across Windsor", CTA "Get a Free Quote".
**Build:** `min-height: 92vh`, `display: grid; place-items: center`, oversized serif.

### P3 — Count-up trust stat band
*Seen: ClickUp, NCOA.*
A 4-column band of big animated numerals + plain-language labels that tick up when
scrolled into view. Numbers beat adjectives.
**Trade example:** "4.9★ from 380 reviews · 60-min emergency response · 0 call-out fees · 12-yr guarantee".
**Build:** IntersectionObserver triggers a rAF count-up; format with commas; respect
`prefers-reduced-motion` (show final values).

### P4 — Hero service-picker pills
*Seen: ClickUp's "Choose features" pill bar.*
A row of toggle pills ("Leak repair / Drain unblock / Water heaters / Emergency") that
swap the hero photo to that exact service. Feels like a configurator; costs almost nothing.
**Build:** tabs + image swap with a quick crossfade; `aria-selected` on pills.

### P5 — Horizontal swipe rails (mobile-first)
*Seen: Audemars Piguet product/services rails, Lovable related-guides carousel.*
Services, recent jobs, or testimonials as big image cards in a horizontal snap-scroll rail
with circular prev/next arrows and a visible scrollbar thumb. Thumb-friendly, no plugins.
**Build:** `overflow-x: auto; scroll-snap-type: x mandatory`; cards `scroll-snap-align: start`.

### P6 — Scroll-reveal with stagger (the cheapest premium feel)
*Seen: Audemars Piguet, IMPACT winners.*
Headlines fade and rise line-by-line as they enter the viewport; image grids cascade with
slight stagger. This single technique does more for perceived quality than any color scheme.
**Build:** IntersectionObserver adds `.in` to `.reveal` elements; CSS
`opacity/transform` transition with per-item `transition-delay` via `--i`.

### P7 — One looping real-work video hero
*Seen: Audemars Piguet (macro video), ClickUp (animated hero), Wildlife Society.*
A 5–20 second muted looping phone-shot video: slow pan across a clean job site, hands at
work, water from a new tap, pressure-wash before/after. One authentic video beats ten
stock photos for trust. Always include a circular pause button (accessibility).
**Build:** `<video autoplay muted loop playsinline>` + pause toggle; poster fallback image.

### P8 — Em-dash text CTAs
*Seen: Audemars Piguet ("— Discover more").*
Replace pill buttons in body sections with small text links led by an em-dash and an
animated underline on hover. Instantly feels designed rather than templated. Keep ONE
high-contrast pill CTA for the primary action (ClickUp rule: one CTA + friction-killer
microcopy like "Free estimates. No obligation." beats four competing buttons).

### P9 — Segmented lead capture
*Seen: NCOA's newsletter checkboxes.*
Three audience checkboxes above the name/phone fields
("I need a repair now / I'm planning a bigger job / I'm a landlord or property manager").
Same form, but every lead arrives pre-segmented for follow-up.

### P10 — Always-visible conversion bar
*Seen: NCOA's utility bar + floating back-to-top; OpenAI's candor.*
A slim top strip with phone number, "Get a Quote" pill, and service area that stays pinned
on scroll; a floating circular tap-to-call button on mobile. Pair with upfront transparent
pricing ("$89 service call, waived with repair") — candor converts.

### P11 — Numbered step strip (anxiety remover)
*Seen: Wozber via IMPACT.*
"1. Book in 60 seconds → 2. We arrive on time → 3. Fixed & guaranteed." Steps up front in
or under the hero, details below. Removes first-timer anxiety. (Note: keep these as
*process* steps with labels — decorative bare numbers stay banned.)

### P12 — Before/after proof gallery before the booking button
*Seen: Mixbook/Wozber "show the finished product before sign-up".*
Real job photos (before/after pairs where possible) with testimonials *beside* the photos,
not on a separate page. Product proof must precede the ask.

---

## 2. Typography & color guidance

- **Pairing:** heavy geometric/display sans for headlines + a readable serif or clean sans
  for body (Lovable's sans-display/serif-body magazine pairing; AP's thin didone serif for
  luxury; NCOA's transitional serif for warmth + authority). Pick ONE pairing per page.
- **Type as hero:** oversized plain-language headlines with generous whitespace
  (ClickUp/WealthSimple). Readability IS the design.
- **Color:** commit to a palette — near-monochrome with color from photography (AP), or a
  bold brand color used sparingly for CTAs and the stat band (NCOA teal/mint, ClickUp
  gradient moments). Never rainbow.
- **Signature micro-devices (cheap, distinctive):** asymmetric photo corners (round one
  corner only — NCOA), hairline dividers (AP), thin colored vertical rule beside card text,
  em-dash CTA leaders, outlined stroke text for giant background words.

## 3. Motion budget & accessibility (non-negotiable)

1. `prefers-reduced-motion`: all reveal/parallax/video motion disables; show final states.
2. Every autoplaying video gets a visible pause control.
3. Motion guides toward conversion: hero → stats → proof → booking. No parallax gimmicks,
   no bounce easing, no decorative floaters.
4. Performance is a design feature (NCOA won on it): lazy-load below-fold images,
   compressed video, system-font fallbacks. A slow pretty page loses to a fast clean one.
5. Contrast and touch targets: white-on-brand or brand-on-white at large sizes; pill
   buttons ≥ 48px tall on mobile.

## 4. Recommended page recipe (top to bottom)

1. **Pinned utility bar** (P10): phone · Get a Quote pill · service area
2. **Hero**: P1 full-bleed photo/video + stacked headline + ONE pill CTA + microcopy —
   or P2 number-block hero when photos are thin; optional P4 service pills
3. **Trust stat band** (P3): 4 count-up stats
4. **Services**: P5 horizontal swipe rail of image cards (not bullet lists)
5. **Proof**: P12 before/after gallery + testimonials beside photos
6. **Process**: P11 numbered step strip ("how it works")
7. **Booking**: P9 segmented form (name, phone, service, preferred date, details) —
   honest demo note on concept pages, call fallback
8. **Footer**: trust-badge row (licenses, review platforms), address, credit line
9. **Floating**: circular tap-to-call on mobile (P10)

Apply P6 scroll-reveal throughout, P8 em-dash links in body sections.

## 5. Anti-patterns (do not ship)

- Bare decorative numbers (S.04, 01, 02 labels) — banned by owner, Sept 2026.
- Stock photos when real job photos exist; sliders/carousels in the hero (one image wins).
- More than one primary CTA competing in a viewport.
- Lorem ipsum or invented claims — every fact traces to the business's own site.
- Motion without a pause control; parallax that fights scrolling; hover-only content.

## 6. Signature interactive mechanics (from the interactive teardowns)

Each concept page should carry ONE signature interaction from this menu — the one that
best fits the business. Full notes in `teardowns/oxman-interactive.md`,
`teardowns/ollivere.md`, `teardowns/chartogne-taillet-firewatch.md`,
`teardowns/bruno-simon.md`, `teardowns/superlist-marcel.md`.

**Cinematic scroll:** scroll-scrubbed outline-to-fill headline (OXMAN) · timed full-bleed
photo crossfade hero (OXMAN) · scroll-pinned before/after reveal (OXMAN — the single most
persuasive pattern for transformation trades) · multi-layer parallax hero, 4–6 layers
(Firewatch — ~30 lines of JS) · foreground "curtain wipe" section transition (Firewatch) ·
scroll-driven mascot that destroys the pain point (Ollivere — one Lottie, no WebGL) ·
scroll-scrubbed background color journey, problem → solution (Ollivere) · horizontal
"service train" convoy driven by vertical scroll (Ollivere) · scroll-driven illustrated
territory map of the service area (Chartogne-Taillet — the single biggest steal) ·
scroll-velocity canvas particles, sawdust/leaves/sparks (Chartogne-Taillet).

**Playful interaction (Bruno Simon — steal the patterns, not the engine):**
proximity-reveal project hotspots on an illustrated service map · fast-travel map modal
("Explore our work") · achievement-style lead-gen loop ("tour all 6 services to unlock a
free inspection," localStorage + confetti) · cinematic GSAP section transitions ·
playful micro-details (magnetic CTA cursor, elastic buttons, reactive tab title).

**Conversion polish (Superlist, Marcel, UMT, Butter, Realevate):** hero-level instant action widget — mini quote
form in the hero (service + ZIP + date) · transparent tabbed service menu with prices ·
named review cards + trust badge wall · always-visible "Open now" status + click-to-call
bar (JS Date logic + tel:) · cursor-aware CTA glow (~15 lines JS) · **audience-routed nav
(UMT):** top-level nav names the visitor ("Homeowners", "Property Managers", "Realtors")
instead of generic "Services" — each audience gets its own mini landing page with headline,
stats, and one CTA; mixed audiences bounce when forced through one funnel · **sticky pill
mini-nav on scroll (Butter):** after the hero, the nav collapses into two floating pills
(brand+menu | "Call now" + "Free quote") that follow the user — conversion stays one tap
away without eating screen space (scroll listener toggling a class + position:fixed) ·
**aspiration + price pill pairing (Realevate):** every hero pairs the emotional photo/headline
with a bordered pill stating the entry point ("DRAIN CLEARING FROM $89", "SAME-DAY SERVICE") —
answers "can I afford this / how fast?" in the first viewport (a styled span; almost zero effort) ·
**symptom-to-service cards (Body Layout):** each service card pairs a plain-language explanation
with one "when to call" signal and three memorable facts, so homeowners match their symptom to
the service instead of reading a service list; keep to the 6 to 10 systems they actually own and
keep tap-to-call sticky above the scroll · **full-spec page under the fancy viewer (PixelVault):**
any visual feature (3D viewer, AR placement, configurator) sits on top of a complete text page
carrying price, availability, materials, care, and measurements, so the page still converts when
the viewer fails · **magnify-style service index (Interaction Library):** a short vertical service
list where the active row enlarges and shows a photo beside it; build with CSS transforms, and give
touch visitors a tap-to-enlarge equivalent, since hover alone fails on phones. ·
**chat-bubble FAQ (Two26):** one-open-at-a-time accordion styled as a text conversation, visitor
question left, business answer right with a logo avatar; pure HTML/CSS/JS, and it instantly makes a
plumber, HVAC, or electrician FAQ feel human, so use real questions ("How much does a call-out cost?",
"Can you come today?") · **mixed-type hero headline (Extrafazant):** one condensed uppercase line
plus one serif-italic accent word in the brand color ("WE FIX IT, *fast.*"); pure CSS with two
webfonts, zero JS, and most of the site's identity in a single line · **honest live countdown
(Grail):** one job plus a giant ticking timer tied to a real cutoff ("One job today. 48 hours to book
it"), plain JavaScript, the highest urgency per line of code on the page; a fake deadline is a dark
pattern, so the cutoff must be real and the terms stated next to it.

**Art direction systems:** heritage "engraved" system — paper grain, engraved serif,
cadastral-map motifs (Chartogne-Taillet) · hollow-outline mega typography (OXMAN) ·
hand-drawn doodle icon system via Figma → Lottie (Ollivere).

**Community warnings (r/web_design thread):** if it's "better on desktop," it's not a good
website — touch and reduced-motion states are acceptance criteria. Commit fully to one
visual direction (minimal OR maximal), never a timid middle. Treat community enthusiasm
as inspiration, not usability proof — validate speed, clarity, and the booking path on a
real phone.

---

*Playbook v2 — updated 2026-09-27 with interactive teardowns (OXMAN, Ollivere,
Chartogne-Taillet, Firewatch, Bruno Simon, Superlist, Marcel, Reddit most-loved); Oct 2026
scan added audience-routed nav, sticky pill mini-nav, and aspiration+price pill pairing
(UMT, Butter, Realevate teardowns); Nov 2026
scan added symptom-to-service cards and full-spec-under-viewer
(Body Layout, PixelVault, Interaction Library teardowns); the live-review revision added the
magnify-style service index from the Interaction Library samples; Dec 2026 scan added chat-bubble
FAQ, mixed-type hero headline, and honest live countdown (Grail, Agrumea Farm, Two26 Studio,
Extrafazant teardowns).
Update it when new patterns prove out; keep the anti-patterns list current.*

