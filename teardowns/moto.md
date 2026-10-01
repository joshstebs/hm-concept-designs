# Moto Finance — Properly Studio (Awwwards SOTD Sep 24, 2026)

- **Reviewed:** 2026-10-01 (live review in browser; browser renderer became unresponsive near the end — final re-verification steps could not run)
- **Live URL:** https://www.moto-card.com/ (plus /partnership)
- **Award:** Awwwards Site of the Day, Sep 24 2026
- **Why it matters:** A cinematic, scroll-choreographed single page selling a premium Visa Infinite card ($2,500/year) — "designed to make the card feel worth carrying before you even apply." The conversion mechanics are ruthless: ONE conversion (app install), ONE repeated CTA ("Apply for Access" 6+ times), desire built through prestige anchoring and ambient social proof. Webflow-built, Lenis smooth scroll, WebGL canvas for the globe-to-card hero. The *mechanics* (marquees, floating notification pills, numbered hover index, full-viewport chapters) are stealable without WebGL; the *framing* (exclusivity, app-install path) is not.

## Interaction model

- Cinematic scroll-choreographed single page. Hero: full-viewport dark scene, photorealistic black-metal "MOTO / Visa Infinite" card on a stone pedestal, giant headline "BUILT FOR MODERN WEALTH", white pill "Apply for Access" CTA, minimal nav (logo | Membership | Partnership | Apply pill).
- **Signature moment:** scrolling morphs a photorealistic night-lights Earth globe into the 3D card — the canvas is literally described as "a globe morphing into a payment card."
- Section rhythm, each ~full viewport: Earth/globe hero → 3D card with parallax floating photo tiles (jet, hotel, dining imagery) → "THE CARD IS ONLY THE BEGINNING" → "SPEND GLOBALLY" with multi-currency marquee (¥20,000 · CHF 40.000 · £15.000 · ₩22.000) → "24/7 CONCIERGE. ANYTHING. ANYTIME." over dark cinematic imagery → "ONE SYSTEM EVERYWHERE GLOBAL SPEND…" → live world-clocks marquee (EDT, BST, EEST, JST, CEST, CST, AEST, CAT, UTC) → "MADE FOR THE PLACES YOU ALREADY MOVE THROUGH" numbered list (01 Hotels, 02 Dining — hover-expandable rows) → "LOCAL REWARDS / ACCESS OUR NETWORK" with floating partner chips (e.g. "Aman, Tokyo") → CTA → two-column categorized FAQ accordion (exclusive open/close — verified by clicking) → footer CTA "A QUIETER WAY TO MOVE THROUGH THE WORLD" → footer.
- **Nav is adaptive:** SVG logo swaps white/dark variants by section background. Verified link targets: "Membership" → "/" (homepage itself); "Partnership" → /partnership (short real page: globe hero + partner chips + footer CTA); ALL "Apply for Access" CTAs → Google Play store page (com.moto.mobile). Footer: Partnerships → /partnership, Benefits → /#benefits, FAQ → /#faq, contact@moto-card.com, +1 888 505 1096, App Store + Google Play badges, Terms/Privacy, LinkedIn/X.
- Card hover: hover dispatched over the hero card; stills showed no dramatic change — mouse-follow tilt NOT confirmed.

## Motion techniques

- Built on **Webflow** (cdn.prod.website-files.com assets, data-wf-*, "Last Published: Sat Sep 26 2026").
- **Lenis** smooth scrolling (lenis classes on `<html>`), manual scroll restoration, global hidden scrollbars.
- WebGL `<canvas>` for the Earth/card 3D scenes; script inventory referenced a three.js / React-Three-Fiber-style stack (not fully confirmed in source).
- CSS marquees with edge-fade masks for the currency and world-clock tickers.
- Scroll-triggered animations with will-change hints (.numbers_list_item, .concierge_column_p, background images); eyebrow text-swap animation (data-eyebrow-change).
- Fluid type system: 62.5% root (1rem=10px), calc() scaling above 1921px, 2.66vw below 500px.
- Also: gtag.js (G-1TWZG170K9), Cloudflare Turnstile, full JSON-LD (FAQPage + FinancialProduct with pricing).

## Typography, color, navigation

- All-caps condensed display sans, huge scale, tight tracking for H1/H2 (uppercase enforced in CSS); small letterspaced eyebrow labels; clean grotesque body.
- Palette: near-black (#0c0d0d), white, dark blue-gray chips, gold accent; dark cinematic photography throughout.
- Nav: only 3 items + pill CTA; burger menu styles exist ≤991px.

## Conversion mechanics

- **One conversion only: app install.** Every CTA ("Apply for Access", repeated 6+ times — nav, hero, mid-page, footer) deep-links to Google Play. No web waitlist form.
- Desire builders: prestige anchoring ($2,500/yr, Visa Infinite), "0% FX globally" chips, concierge fantasy (floating "Jet Booked" / "Hotel Booked" / "Transaction Successful" notification pills in hero), association (Aman Tokyo partner chips, on-page Awwwards SOTD badge), exclusivity language ("Apply for Access", applications "reviewed periodically").
- Trust: JSON-LD FAQPage schema, 24/7 phone/email, Terms/Privacy, App Store presence.

## Stealable mechanics for trade businesses (ranked by wow-per-effort)

1. **Live "dispatch board" ticker** (effort: LOW — CSS marquee + tiny JS). Thin marquee above the fold with live clock / "Now serving: Oakdale • Riverside" / next-available slot. Motion + live data signals a real operating business.
2. **Floating "job done" notification pills** (effort: LOW — CSS float animation). Over the hero: "Furnace fixed — 4.9★", "Drain cleared in 42 min" — ambient social proof instead of a testimonial wall. Borrows Moto's "Jet Booked" fantasy.
3. **Numbered hover-expand service index** (effort: LOW–MEDIUM). 01 Plumbing / 02 Drain cleaning… full-width rows revealing image + blurb on hover. Scannable, premium, zero scroll fatigue.
4. **Sticky full-viewport chapters** (effort: LOW). One idea per screen — Problem → Proof → Services → Reviews → Call CTA — alternating dark/light with giant uppercase headlines. Forces message discipline; looks expensive in any builder.
5. **Categorized two-column FAQ** (effort: LOW). Pricing & estimates / Warranties / Service area, exclusive accordion + FAQ schema. Kills price objections pre-call and wins SEO.
- **Bonus:** copy the CTA discipline, not the CTA — repeat one pill ("Call now" / "Get a quote") after every section like Moto repeats "Apply for Access."

## What NOT to copy

- WebGL/3D hero scenes — slow phones, costly, zero value for a plumber.
- App-install conversion path — trades need calls/forms.
- Velvet-rope exclusivity framing ("apply for access", $2,500/yr) — inverts trade trust.
- Hijacked smooth scroll + hidden scrollbars — accessibility/usability cost.
- Ultra-minimal 3-link nav — hide nothing; show phone, service area, reviews.
- Awwwards badge as trust signal — use Google reviews + license numbers instead.

## Caveat

Browser renderer became unresponsive before final verification: 390px mobile rendering/touch, prefers-reduced-motion support, and live ticking of the world clocks are NOT verified. Code shows responsive intent (burger ≤991px, fluid type ≤500px, touch detection) but nothing visually confirmed; prefers-reduced-motion handling not found in reviewed styles — flag as likely absent. WebGL globe/card + layered parallax are GPU-heavy; treat mobile as "probably degraded," not a badge. Mouse-follow card tilt not confirmed.

## Sources

- Awwwards SOTD page: https://www.awwwards.com/sites/moto-finance
- Live review 2026-10-01 of https://www.moto-card.com/ (confirmed as the awarded site) + /partnership; page-source inspection (Webflow + Lenis + WebGL canvas; exact 3D library unconfirmed)
