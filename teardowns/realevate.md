# Realevate — Or Halevi + MAKETHECUT® (Awwwards SOTD Sep 27, 2026)

- **Reviewed:** 2026-10-01 (live review in browser)
- **Live URL:** https://realevate.agency/ (reached via the "visit website" link on the Awwwards SOTD page)
- **Award:** Awwwards Site of the Day, Sep 27 2026 (score 7.22)
- **Why it matters:** Global real estate marketing agency (Cyprus, Montenegro, Georgia; entry from €100,000) that pairs aspiration (full-bleed photography) with commercial clarity (a price pill in the first viewport of every page). The standout mechanics are a scroll-triggered "selection experience" (page shrinks to 38% and docks while 4 color-coded category cards rise), GSAP + custom SPA page transitions, giant scroll-panning headlines with inset photos, and an auto-navigate "Next: [Category]" footer. Also a cautionary study: landscape-blocker overlay, disabled text selection, hijacked scroll — a list of what-not-to-copy for task-driven visitors.

## Interaction model

- **Loader (homepage only):** fullscreen navy (#1F2B5E) preloader; hero photo reveals via clip-path from center while a % counter runs (caught at "99") plus an 8px progress bar at the bottom; exits to white.
- **Homepage = one-screen splash.** Scrolling DOWN hijacks into the selection experience: the page shrinks to 38% scale and docks at the bottom while 4 full-height category cards rise from below on a light-grey (#e3e5eb) backdrop. Same menu opens via the persistent "Our Selection" pill (bottom-right). Closes via Escape or clicking the shrunken page.
- **"Our Selection" menu:** 4 cards — By The Sea (navy), Evergreen (green), Urban Living (dark plum), Rare Gems (near-black) — each with brand symbol, vertical rotated title, short description, photo. Hover (desktop): card brightens, photo zooms ~1.045x, soft-light sheen fades in. Clicking SPA-transitions to that category page (verified: Urban Living card → /urbanliving).
- **Persistent chrome:** top-left "About", top-right "Contact" (underlines draw in on hover), centered REΛLEVATE wordmark, bottom-right "Our Selection" outlined pill (fill slides in on hover) + hamburger. Hamburger opens a bottom-right card menu: Home / About / Contact in large serif with per-letter rolling hover animation, plus WhatsApp and Email links with sliding icons.
- **Category pages** (/bythesea, /evergreen, /urbanliving, /raregems): giant scroll-linked marquee title (pans horizontally with scroll) with inset photo layered over the type; subheadline + "STARTING FROM 100,000€" bordered pill; long scroll: full-bleed parallax images, editorial intro, drag-to-scroll photo gallery (tilted track, prev/next circular arrows, custom "drag" cursor), serif pull-quotes with authority attribution (Knight Frank), stat article blocks (e.g. 40% waterfront premiums), second parallax image, CTA ("Secure Your Place By The Sea" + "Speak With Us →" to /contact), then a "Next: [Category]" full-screen preview with a circular "Scroll" affordance — scrolling past it AUTO-NAVIGATES to the next category page (verified: "Next: Evergreen" → landed on /evergreen).
- **Scroll:** custom virtual smooth-scroll (body overflow:hidden; JS translates content; custom slim scrollbar on desktop, hidden on touch). Native scrollbar hidden.
- **Custom cursor (desktop):** difference-blend circle; becomes a drag badge over the gallery; a navy "Play/Stop" label badge over the About video.
- **Contact page:** giant vertical rotated "Contact" marquee, "Let's talk.", Office/WhatsApp/Phone channels (email has copy-to-clipboard with "Email Copied" feedback), Investors/Partnership tab switcher, minimal underline-style form (name, email, phone, country, budget, goal, destination, timeline, message, consent checkbox, Send). Not filled or submitted.

## Motion techniques

- **GSAP + ScrollTrigger + SplitText**, self-hosted (js/gsap.min.js, scrolltrigger.min.js, splittext.min.js) — matches the Awwwards "Technologies" listing. No Lenis; smooth scroll is custom (body.smooth-scroll-ready, virtual scroll container).
- Custom SPA page-transition system: #page-stage / #page-stage-incoming with classes is-spa-transitioning, home-logo-transition, category-next-transition, selection-swap-transition; black separator wipes.
- CSS techniques: clip-path inset reveals, scroll-driven marquee translate, parallax translate+scale on images, SplitText line reveals (lines slide up from clip-path with slight skew), gradient slide-fill buttons, underline wipe/scaleX microinteractions, per-letter rolling text.
- AVIF images with responsive srcsets, lazy loading; full JSON-LD schema (Organization, RealEstateAgent, FAQ, destinations with yields 5–10%).

## Typography, color, navigation

- Type: Google Sans 500 (body + giant 16vw marquee headlines); Roslindale Display 300 serif (quotes, nav-menu links, CTA headings, contact vertical title); Monument Extended (the "STARTING FROM 100,000€" price pill, uppercase, letterspaced). Custom arrow-R wordmark.
- Palette: core navy #1F2B5E + white (as Awwwards states), muted lavender-grey #626C95, light grey #e3e5eb menu bg — PLUS per-category themes: By The Sea #222A4C, Evergreen #36614D, Urban Living #2D1C2D, Rare Gems #1C181D (each with muted variant). The entire chrome re-themes per category.
- Nav: Home / 4 category pages / About / Contact; top text links + bottom-right persistent controls + hamburger card menu.

## Desire + choice pairing

Hero formula on every page: oversized emotional headline + inset aspirational photograph + bordered price pill ("STARTING FROM 100,000€", Evergreen 150,000€) — aspiration and entry price in the first viewport. Category pages layer authority content (Knight Frank quotes, yield/premium statistics, scarcity arguments) between lifestyle imagery, ending in a direct CTA. Entry prices step up by category, matching positioning.

## Stealable mechanics for trade businesses (ranked by wow-per-effort)

1. **Scroll-to-reveal service chooser** (effort: MEDIUM — CSS transforms + small JS toggle; cards are plain links). A persistent "Our Services" pill; tapping it (or scrolling past the hero) shrinks the page and raises 4 big service cards (Plumbing / HVAC / Electrical / Drain Cleaning), each with its own color + photo; one tap goes to the service page. Turns "which service do I need?" into a satisfying tactile moment. Keep card count to 3–5; use photos of real work.
2. **Giant scroll-panning headline with inset photo** (effort: LOW–MEDIUM — no library strictly needed: rAF + transform). Oversized headline ("Furnace Fixed Fast.") that slides horizontally with scroll, with a photo window cut into the type. Huge perceived production value. Trade use: per-service-page hero ("No Drips. No Drama." + technician photo).
3. **Aspiration + price pill pairing** (effort: LOW — a styled span). Every hero pairs the emotional photo/headline with a bordered pill stating commercial clarity ("DRAIN CLEARING FROM $89", "SAME-DAY SERVICE", "FREE ESTIMATES"). Answers "can I afford this / how fast?" in the first viewport.
4. **Slide-fill buttons + animated underlines** (effort: LOW — pure CSS). Outlined CTA buttons whose fill slides in on hover/tap; nav links with animated underlines. Makes "Book Now" / "Call (555) 123-4567" feel premium with zero imagery.
5. **Scroll-driven credibility sections** (effort: MEDIUM — IntersectionObserver + CSS; GSAP optional). Full-bleed parallax job photos, headings revealing line-by-line, stat blocks ("4.9★ · 2,300 reviews", "Licensed & Insured", "60-min emergency response") — Realevate's Knight-Frank-quote formula translated to reviews/credentials. "Why choose us" band on every service page.

## What NOT to copy

- Hijacked homepage scroll that opens a menu instead of scrolling — a homeowner with a burst pipe needs your phone number, not a splash screen. Keep a normal scrolling homepage with sticky tap-to-call.
- The "Please rotate your device" landscape blocker — never block a paying customer from reaching you; make landscape work.
- Disabled text selection site-wide — customers must be able to copy your phone number/address.
- Auto-navigating to the next page when scrolling past the footer — disorienting; use a normal "next service" card link.
- Percentage preloader on load — pure friction for task-driven visitors; show content immediately.
- Hover-only affordances as the only cue — most trade traffic is touch; every action must work without hover.
- Custom difference-blend cursor — zero conversion value, can render unusably on some backgrounds.

## Caveat

Portrait phones (≤650px) get a genuine responsive layout (stacked selection cards, enlarged touch targets, 16px form fields, repositioned nav). But **landscape phones get a full-screen "Please rotate your device" overlay that blocks the site** — intentional, and a hard don't-copy. Reduced-motion support is minimal: the stylesheet only disables a few CSS transitions under prefers-reduced-motion; GSAP scroll/parallax/marquee behavior under reduced motion is unverified. Text selection is disabled site-wide.

## Sources

- Awwwards SOTD page: https://www.awwwards.com/sites/realevate (SOTD Sep 27 2026, score 7.22, by Or Halevi and MAKETHECUT®, palette #1F2B5E + #FFFFFF, tech Node.js/GSAP/Javascript)
- Live review 2026-10-01 of https://realevate.agency/ (visit-website href confirmed before clicking). Contact on site: info@realevate.agency, +972-54-602-0690 (WhatsApp), offices Tel Aviv/Herzliya.
