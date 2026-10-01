# Butter — ToyFight® (Awwwards SOTD Sep 28, 2026)

- **Reviewed:** 2026-10-01 (live review in browser)
- **Live URL:** https://www.butter.video/ (reached via the "Visit Site" link on the Awwwards SOTD page)
- **Award:** Awwwards Site of the Day, Sep 28 2026 (score 7.5)
- **Why it matters:** "The first video editor where creatives can build and remix custom design tools right on the timeline." The marketing page is a showroom, not a sandbox — and it's a masterclass in *explaining a novel product*: abstract claim → concrete UI proof → new vocabulary ("there's a block for that") → persona ramps ("Create in 3 ways": Remix / Describe / Code) → social proof → deep links into the product. The verifiable stack is Next.js + Lenis + CSS — the Awwwards p5.js tag could NOT be corroborated on the homepage (no p5.js script, no `<canvas>` in the DOM; likely refers to the editor side). Most stealable mechanic: the sticky pill mini-nav that keeps the conversion one tap away after the hero.

## Interaction model

Mostly "interactive-looking" rather than truly interactive:

- **No live demo or draggable timeline.** The hero-centerpiece "timeline" panel (play/pause button, timecode 00:01.25/00:12, 5 glossy squircle block tiles) is a static mock: clicking play produced no visible state change; hovering tiles produced no effect.
- **Real interactions observed:** (i) two click-driven accordions — "Create in 3 ways" (Remix / Describe / Code, each expanding a description panel) and "Get the look" (clicking a studio name — Justified, Dedcool, Sad Wild Thing — swaps the large campaign visual and reveals thumbnail tiles; hover does NOT swap, click only). (ii) A global custom-cursor tooltip chip reading "Add butter" that follows the pointer over the blocks library and feature cards. (iii) Scroll-driven system: Lenis smooth scrolling (confirmed via `<html class="lenis lenis-scrolling">`), a floating pill mini-nav appearing after the hero (left pill: logo + hamburger; right pill: Login + "Try for free"), an infinite brand-logo marquee (24 logos, duplicated sets for a seamless loop), a templates marquee, and reveal-on-scroll section animations.
- The actual interactive product lives behind deep links: "Get Started"/"Try for free" → https://app.butter.video/register; "Open X in Butter" → https://app.butter.video/<template> (e.g. /ilovecreatives).

## Motion techniques

- **Next.js app**; assets from marketing.butter.video; CMS images from images.prismic.io (Prismic); two custom preloaded woff2 fonts.
- p5.js tag UNVERIFIED on this page: no p5.js script src in markup, no `<canvas>` elements in DOM/accessibility tree, every "demo" a static image. (No JS execution available to inspect bundled chunks; tag likely refers to the editor.)
- Dev easter egg: a "Show performance panel" button in the hero plus a large injected stylesheet for a custom FPS/GPU/CPU perf overlay (.perf-panel with gauges, glassmorphism, dark/light themes). The button wasn't triggerable with available automation, so the panel itself was never seen live — but its presence signals the team instruments render performance, consistent with a motion-heavy build.

## Typography, color, navigation

- Type: massive tight-tracking neo-grotesk display headlines; black script "Butter" wordmark (logo + giant footer); monospace eyebrows ("There's a block for that", "Get the look", "Create in 3 ways"); neutral grotesk body.
- Color: warm off-white/cream background, black type, dark charcoal product-mock panels, pastel gradients (baby blue/pink/mint) inside media, iridescent pink-cyan-purple extrusion under the footer's giant "Butter®" script, rainbow-gradient border on the Export-button mock, green "NEW" badge, orange/red/blue glossy block tiles.
- Nav: desktop top bar (Product, Blocks, Templates, Pricing, Blog + Login + Try for free); mobile hamburger ("Toggle menu") opening descriptive links ("Blocks — Browse 1000s of butter blocks"); scroll-triggered floating pill mini-nav; footer columns (Explore / Socials: Instagram, Youtube, X, LinkedIn, Pinterest / Resources: Figma Plugin / Legal: Privacy, Cookie, Terms). Skip-to-content link and iubenda cookie consent ("Reject all" works) present.

## How it explains a novel product (onboarding/education flow)

Giant claim ("Engineered for Creativity") → concrete subhead ("the first video editor you can build on") → hero product render → brand-logo social proof → one-sentence explainer headline with inline image chips → product-as-UI visual proof (mock timeline) → vocabulary lesson ("There's a block for that" — everything is a reusable block) → customization mocks (dials/sliders/prompts/code) → toolkit/save-share → familiar feature grid (Import / Edit / Enhance / Ship — maps to existing mental models) → three persona ramps ("Create in 3 ways": Remix for remixers, Describe for AI users, Code for developers) → brand-inspired templates → "Get the look" studio showcase with deep links into the app → footer CTA. Pattern: abstract claim → concrete UI proof → new vocabulary → persona ramps → social proof → deep-link into product.

## Stealable mechanics for trade businesses (ranked by wow-per-effort)

1. **Sticky pill mini-nav on scroll** (effort: LOW — scroll listener toggling a class + position:fixed pills; CSS only after that). After the hero, nav collapses into two floating pills (brand+menu | call+quote) that follow the user. Keeps the conversion one tap away without eating screen space. Trade use: left pill = logo + menu; right pill = "Call now" + "Free quote" — always visible while reading services.
2. **Headline with inline image chips** (effort: LOW — inline-block `<img>` with border-radius, sized in em so it scales with type). Butter embeds rounded-square photo chips inside the giant headline ("Butter 🧈 is the first video editor…"). Packs visual proof into the first viewport; memorable and playful. Trade use: "We fix [photo: burst pipe] leaks in [photo: van] one visit" — inline before/after thumbnails inside the H1.
3. **Click-to-swap service showcase** (effort: LOW–MEDIUM — a few lines of JS toggling an active class). A list of named options where clicking swaps a large visual + description + CTA ("Get the look" pattern). Lets visitors self-select their problem; interactive but dead simple. Trade use: "Pick your problem: Burst pipe / No hot water / Blocked drain / Annual service" → each swaps the big photo, a 2-line explainer, and a "Book this fix" button.
4. **Infinite trust marquee** (effort: LOW — CSS keyframes translateX with duplicated content; add prefers-reduced-motion pause). Seamless auto-scrolling strip of logos/badges in zero vertical space; motion draws the eye. Trade use: certifications, supplier badges (manufacturer partners), review-platform logos, "500+ 5-star reviews" cards.
5. **Service-as-UI mock panel** (effort: MEDIUM — one designed static mock in HTML/CSS; faking it is fine — Butter does exactly this). Present the offering as a sleek faux interface: "Your repair, visualized" — a mock job card: dispatcher assigned → van en route (live ETA) → fixed & invoiced, styled like an app timeline. Makes an abstract service feel concrete and modern; differentiates from stock-photo competitors.

## What NOT to copy

- Fake interactivity: Butter's play button and tiles look clickable but do nothing. On a trade site, a dead "Book now" or non-working widget destroys trust — every CTA must work.
- Aesthetic flex over clarity: giant display type + script logo + mono eyebrows are a brand-identity flex; trade sites need instant clarity first (phone, service area, price cues, license info).
- Heavy creative-coding hero pieces: canvas/p5-style experiments hurt load time and SEO on local-service sites where most traffic is mobile Google search — keep motion to cheap CSS (marquees, reveals).
- Funneling everything into an app signup: trades should keep the quote/booking flow ON the site.
- Marquee/consent overload and the FPS-panel gimmick: one trust marquee is enough; dev easter eggs impress award juries, not homeowners.

## Caveat

Mobile/touch at ~390px and prefers-reduced-motion support could NOT be verified (tooling has no viewport-resize or JS execution). Indirect evidence: a dedicated mobile nav exists and CSS contains responsive breakpoints (e.g. perf-panel @media max-width:480px). Treat "better on desktop" as an unverified caveat — the page is dense with wide mock panels that likely strain small screens, but this was not observed. p5.js usage unverified on the homepage; the "Show performance panel" overlay never seen live; anything inside app.butter.video untested.

## Sources

- Awwwards SOTD page: https://www.awwwards.com/sites/butter (ToyFight® submission, SOTD Sep 28 2026, score 7.5)
- Live review 2026-10-01 of https://www.butter.video/ (Visit Site link). p5.js tag NOT corroborated in page DOM.
