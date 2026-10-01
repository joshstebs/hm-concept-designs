# UMT — Atomicdust (CSS Nectar SOTD Sep 23, 2026)

- **Reviewed:** 2026-10-01 (live review in browser)
- **Live URL:** https://umtglobal.com/
- **Award:** CSS Nectar Site of the Day, Sep 23 2026
- **Why it matters:** B2B time-critical freight management site. Not a design showpiece for its own sake — it's a *conversion machine* built on WordPress + Kadence: audience-routed navigation (Shipper / Carrier), count-up stat band, icon promise cards, split CTA buttons, and a persistent REQUEST A QUOTE funnel. Nearly every mechanic is stealable for trade businesses with vanilla JS/CSS — no WebGL anywhere.

## Interaction model

- **Audience-based navigation:** top-level SHIPPER → /shipper/ and CARRIER → /carrier/ route different visitor types to dedicated landing pages. Shipper page hero: "Ship with Confidence. Every Load, Every Lane." with audience stats (697+ / 1244+ / 74k+ / 10k+) and a route-map card with a "98.4% ON TIME" badge. Active nav item highlighted in lime. Utility eyebrow nav (JOIN OUR TEAM, ABOUT, INSIGHTS, FAQS, CONTACT US) sits above the main nav (SOLUTIONS, SHIPPER, CARRIER, SECURITY + TECHNOLOGY, COMPANY) plus a REQUEST A QUOTE CTA.
- **Animated stats:** confirmed count-up on scroll-into-view. Reloading with the lime stat band at the viewport edge caught "0k+" mid-animation (target 74k+) while 697+ and 1244+ had finished — staggered, eased, ~1.5–2s.
- **Icon promise cards:** three lime icon cards (clock "24/7/365", driver-identity card icon, ELD/GPS satellite icon) plus a fourth outlined CTA card ("SEE HOW WE TRACK EVERY LOAD →") on a navy gradient background.
- **Accordion sections:** Transportation / Logistics / Managed Services expand smoothly; active title turns lime, content reveals with lime divider rules and a LEARN MORE link.
- **Auto-scrolling client logo carousel** (logos shifted position between screenshots), giant italic footer marquee "WHEN IT MATTERS."
- **Solutions mega-menu** with expandable accordions plus a lime promo panel ("Ready to Move Your Freight?" + CONTACT US).
- **Signature section transitions:** "barcode" dashed divider strips between sections (lime dashes on navy, navy dashes on white), angled/diagonal cuts (hero photo edge), alternating full-bleed color blocks (navy → white → lime → navy → gradient navy). Reveal-on-scroll is gentle fade/slide.
- **Hover/click:** nav links get lime underline on hover/active; split CTA buttons (solid pill + separate arrow chip) subtly darken + lift with soft shadow on hover; accordion + mega-menu toggles are click-driven.

## Motion techniques

WordPress + Kadence theme/blocks (child theme `atmdst-child` = Atomicdust), Kadence Blocks Pro slider bundling Splide for the logo carousel. No GSAP/WebGL evidence — count-up, reveals, accordion, carousel, marquee are all achievable with CSS transitions + IntersectionObserver + Splide. DevTools network inspection wasn't available; stack identified from page source.

## Typography, color, navigation

- **Palette:** deep navy #173240 + lime #dbf570, mid-blue #2B6CB0 accents; navy→blue gradient on footer/approach sections.
- **Type:** Eurostile family (custom WOFF/WOFF2: Normal, Medium, Heavy) for display — the italic ultra-bold "WHEN IT MATTERS"; Geist for body; Inter for headings; Saira (uppercase, letterspaced) for nav.
- **Buttons:** lime or navy pills, often split "label + arrow chip" pairs; headlines mix light + heavy weights ("Ready To / Move Your Freight?") with lime underline-bar accents; giant outlined background words ("TRANSPORTATION") as section watermarks.

## Trust-building → quote conversion

Funnel: audience routing (Shipper/Carrier) → proof stack (real truck/driver photography, named client logos — UPS, FedEx, USPS, WestRock, Hobby Lobby, McLane, TForce Freight — 98.4% on-time badge, stat band 697+ trucks / 1244+ trailers / 74k+ loads / 10k+ team drivers) → persistent REQUEST A QUOTE CTAs (header pill, hero, mid-page, footer block) → short 4-field form at /contact/ (name, email, phone, freight-needs message + Cloudflare challenge + "Get My Quote"). Human contact fallbacks everywhere: phone +1 (314) 816-5808, dispatch@/safety@/accounting@ emails, two physical office addresses, LinkedIn/Facebook. Careers gets its own APPLY NOW funnel — a separate conversion lane, smart for hiring trades too.

## Stealable mechanics for trade businesses (ranked by wow-per-effort)

1. **Count-up stat band** (effort: ~2–4 hrs, vanilla JS + IntersectionObserver + rAF easing, staggered). Full-width brand-color band where 3–4 stats tick up when scrolled into view. Motion + real numbers build instant credibility and pause thumbs mid-scroll. Trade use: "1,200+ Happy Customers / 15 Yrs in Business / 4.9★ Average Rating / 60-Min Response". Use real numbers only.
2. **Audience-routed nav** (effort: ~1–2 days, copy + 2–3 landing pages). Top-level nav items that name the visitor ("Homeowners", "Property Managers", "Realtors") instead of generic "Services". A mixed audience bounces; named routes make each visitor feel spoken to. Trade use: HOMEOWNERS → residential services + financing; LANDLORDS → maintenance plans; each with audience-specific headline, mini-stats, one CTA.
3. **Icon promise cards** (effort: ~4–6 hrs, 3 SVG icons + CSS grid). Three brand-color cards with simple icons distilling guarantees (24/7/365, GPS-tracked, driver identity → for trades: "Licensed & Insured", "Upfront Flat Pricing", "Same-Day Service", license number in fine print). Icon + short line beats paragraphs.
4. **Split CTA buttons + brand accent pairing** (effort: ~2–3 hrs CSS). Solid pill CTA + separate arrow chip, hover lift/shadow; lime-underline headline accents; high-contrast brand pair (deep charcoal/navy + neon lime/amber). Sticky header "GET A QUOTE" split button + click-to-call.
5. **Signature section dividers** (effort: ~3–5 hrs CSS). "Barcode"/dashed divider strips + angled section edges + alternating dark/light blocks instead of a flat white page. Gives a template site custom rhythm with near-zero performance cost. Trade use: dashed "caution-tape" strip between sections, angled hero photo edge.
6. **Client/review logo marquee** (effort: ~4 hrs, Splide or pure CSS). Auto-scrolling grayscale trust strip. Trade use: "brands we install" (Lennox, Trane, Kohler) or Google/Yelp/BBB badges — real logos only, never fakes.

## What NOT to copy

- Mega-menu accordions — overkill for a 5-page trade site; simple dropdowns or service anchors win.
- Giant outlined watermark words — need lots of empty canvas; look barren on small sites.
- Hero as art — trades need phone number + service area in the hero, not a brand statement.
- Logos you don't have — fake client logos destroy trust; use reviews/ratings instead.
- Form friction — UMT's Cloudflare challenge + 4 fields works for B2B; trades should minimize (name/phone/service) with tap-to-call everywhere.
- Jargon nav ("SECURITY + TECHNOLOGY") — trade nav must be Services / Service Area / Reviews / Contact.

## Caveat

Mobile/touch at 390px and reduced-motion behavior could NOT be verified (tooling had no viewport resize/emulation). The source shows dedicated mobile scaffolding (Kadence mobile header builder, #mobile-drawer, 1024px/767px breakpoints), but the mobile view is unconfirmed. Treat as desktop-first unverified — trade sites are 70%+ mobile and must be verified mobile-first before borrowing.

## Sources

- CSS Nectar award page: https://cssnectar.com/css-gallery-inspiration/umt-website/ ("visit website" href confirmed as https://umtglobal.com/)
- Live review 2026-10-01 (desktop 1600px), page source inspection (WordPress + Kadence + Splide identified; full JS library list unconfirmed)
