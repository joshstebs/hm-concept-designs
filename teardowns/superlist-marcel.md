# Superlist & Marcel — conversion-polish teardowns

**Reviewed:** 2026-09-27
**Why they matter:** Superlist ("Superlist is amazing!!") and Marcel (a restaurant site that "immediately stood out") were community picks in r/web_design's most-loved thread. Both are masters of *conversion polish* — the layer our trade-business pages need most.

---

## Superlist — https://www.superlist.com/

Product marketing for a tasks/notes app (from the Wunderlist creators). Built on Framer — scroll-choreography heavy, but every motion carries the product forward.

- **Hero:** big declarative H1 ("Tasks, notes, and plans. Finally in one app."), credibility subline, then the **actual product window rendered large immediately below the copy** — the product IS the hero, floating over ambient red/pink gradient washes on dark. A floating "Ask about this meeting…" AI pill demos AI as a conversation before you read a word about it.
- **Type:** custom geometric grotesque (Haffer XH), big, tight, confident; body copy short and plain-spoken.
- **Color:** dark navy/charcoal canvas + **one loud signature accent** (hot red-orange pill CTA); soft red/pink/purple ambient gradients behind sections. One accent owns the action.
- **Demo stacking:** static app-window hero → use-case cards ("Plan your day" / "Stay on top of work" / "Keep home in sync") → "Everyday superpowers" feature grid → AI voice/meeting-notes section with "Quick add from anywhere" pill → natural-language example ("Dentist Friday at 2pm"). Shows, then tells, then shows again.
- **Dual CTA:** "Sign up for free" (pill, repeated) + "Download the app," mirrored in sticky nav and echoed in the final CTA. Low-commitment primary, zero pricing pressure above the fold.
- **Signature micro-interactions:** the fake-input AI pill; **real-name app-store review cards** (Yuraice, FortierP, Clément…) with star counts — social proof that feels human; playful feature labels ("Fast AF"); ProductHunt award badges woven next to features; a huge "Compare" footer (Wunderlist/Todoist/Notion/Asana/Trello) doubling as an SEO net.

## Marcel — https://marcelatl.com/

Ford Fry steakhouse, Atlanta. A 2015-era WordPress build — **photography and typography carry it, not novelty tech.** Proof that restraint + craft beats frameworks.

- **Photography/mood:** full-bleed hero photo slider (center-mode, faded edges), dark editorial candlelit atmosphere, gold "marcel" type logo, ornamental dividers, illustrated section headlines — a printed-menu feel. Copy is literary and playful. Mood sold through words AND images.
- **Type:** three voices — Franklin Gothic URW for UI/labels, Roboto Slab + Old Standard TT for editorial serif moments. Structured sans for facts, serif for romance.
- **Menu presentation:** tabbed menu types (DINNER / BEVERAGES / DESSERT / WINE LIBRARY), clean name-plus-price rows grouped by course. No PDF-only menus, no clutter — scannable like a real menu.
- **Booking flow:** frictionless and redundant — "FIND A TABLE" widget (date/time/party-size + Book a Table, OpenTable), "make a reservation" graphic button beside hours, separate private-dining path, click-to-call tel: link, live date badge, dinner hours in the hero. **Every conversion path is one click from anywhere.**
- **Motion:** subtle fades/slides (GSAP, Slick autoplay, sticky header, preloader, lightbox gallery). Attention stays on photography.
- **Trust:** MICHELIN Selected 2025 badge, press-quote panel, gift-card panel, takeout banner, mailing-list signup.

## Top 5 steal-able ideas for trade business pages (ranked by conversion value)

1. **Hero-level instant action widget** (Marcel's "FIND A TABLE") — mini quote form in the hero: service type + ZIP + preferred date + "Get my quote." Collapses "learn about us" into "start the job." Plain HTML form → booking URL; zero JS framework.
2. **Transparent tabbed service menu with prices** (Marcel's menu tabs) — "Repairs / Installs / Maintenance" tabs with flat name-plus-price rows. Price transparency is the #1 trust-builder for trades. Simple CSS/JS tabs, static HTML.
3. **Named review cards + trust badge wall** (Superlist's real-name reviews + Marcel's MICHELIN badge) — 6–8 short reviews with real first names, neighborhoods, star counts; one badge row (licensed/insured, BBB, Google rating, years). Static cards, no carousel library.
4. **Always-visible "Open now" status + click-to-call bar** (Marcel's live hours strip) — sticky strip: "Open now · until 6pm · (555) 0134" via a few lines of JS Date logic + tel: anchors. Answers the two most common mobile questions instantly.
5. **Before/after photo slider as the hero** (Marcel's full-bleed carousel) — one dominant before/after or "our work" slider with faded edges and autoplay. Real phone photos outperform stock.

## The lesson
Superlist shows how to demo instead of describe; Marcel shows that a 2015 WordPress site with great photography, confident type, and zero-friction booking paths still beats most modern builds. For our concept pages: **prove with the hero, price transparently, and never let the booking path be more than one click away.**
