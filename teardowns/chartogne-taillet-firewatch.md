# Chartogne-Taillet & Firewatch — cinematic scroll teardowns

**Reviewed:** 2026-09-27
**Why they matter:** both highly recommended in r/web_design's "most beautiful website" thread — Chartogne-Taillet for its animated vineyard map ("map animations are so awesome"), Firewatch for its legendary parallax forest.

---

## Chartogne-Taillet — https://www.chartogne-taillet.com/en

Champagne house site. Concept: **"dive through the wine's plots"** — explore vineyard plots (lieux-dits) on a living map. Story spine: 7th-century wine growers of Merfy, Benedictine monks dividing hillsides by geology.

**The map:** two villages (Merfy, Saint-Thierry; plus Avize and Oger) faithfully reconstructed from satellite photos — every road and parcel reproduced, low-poly houses/trees duplicated hundreds of times — rendered to look like a **15th-century French engraved map**: sepia parchment, survey grid (A–D / 0–7), framed inset maps, red location markers, crosshair pins.

**How scroll drives it:** scrolling "dives" you through the plots; the watercolor particle animation's strength is regulated by scroll. Hovering a land section fills it subtle red to signal clickability. Scene transitions use an **animated dot wipe** (expanding dots). Plot chapters open on huge engraved serif titles ("LES FONTAINES") over illustrated vineyard landscapes, with a plot-name strip styled like a cadastral roll.

**The engraved look is faked, not drawn** (per the building agency's case study, Studio Immersive Garden — developer is Bruno Simon): 4-pass WebGL — data pass encodes opacity/hatching/depth in RGB channels; highlight pass tints hovered plots; compositing pass runs edge detection + Perlin noise to fake irregular pencil strokes, then overlays paper texture; overlay pass draws the entire UI in WebGL. Watercolor moments: low-poly vines converted to GPU particles with pigment-propagation simulated in shaders. Dynamic quality scaling with per-browser memory.

**Age gate doubles as loading screen** — the experience boots behind it. Built with Eleventy, hosted on Netlify.

### Steal-able mechanics (wow-per-effort, standard web tech)
1. **Scroll-driven illustrated "territory map" hero** — stylized SVG map of the business's service area; scroll zooms/pans between districts, each stop surfacing a service, stat, or testimonial. The single biggest steal. (SVG + GSAP ScrollTrigger.)
2. **Scroll-velocity-driven particle texture** — canvas 2D particles (sawdust, leaves, sparks) whose drift/intensity follows scroll speed. Cheap, big atmosphere payoff.
3. **Heritage "engraved" art direction** — paper-grain overlay, engraved serif display type, cadastral-map motifs, letter-spaced labels. Near-zero tech cost (CSS/SVG filters + fonts); makes a local trade feel established.

---

## Firewatch — https://www.firewatchgame.com/

Game promo site (Campo Santo). Footer dated 2026 — still live.

**The parallax forest:** hero is **9 stacked image layers** — peach-to-gold gradient sky, glowing sun disc, layered mountain silhouettes, three pine treelines at increasing scale, right-side tree cluster, near-black foreground layers (cliff with lone hiker silhouette, fire lookout tower, telephone wires, birds). Mouse shifts layers subtly (depth parallax). Scroll translates layers at different rates — sun/mountains/treelines slide up faster while the dark foreground tree band moves slower, acting as a **"curtain wipe"** that merges seamlessly into the dark maroon content background. The FIREWATCH badge drifts over the bright sky as you scroll. One fixed intense sunset; the "shift" is the wipe from blazing orange-gold into deep maroon/black sections.

**Story through scroll:** after the wipe, a conventional but beautifully art-directed sales page — "AVAILABLE NOW FOR $19.99" in wide-tracked gold caps, ribbon-style platform buttons, trailer embed, then the pitch beats ("The year is 1989. You are a man named Henry…"), screenshots, press quotes.

**Type & mood:** bold condensed grotesque badge logo; condensed sans nav; wide-tracked thin gold caps on dark maroon. Warm, nostalgic, lonely-wilderness mood.

### Steal-able mechanics (wow-per-effort, standard web tech)
1. **Multi-layer parallax hero** — 4–6 PNG/SVG layers (sky, distant tree line, mid trees, foreground silhouette) at different scroll speeds + slight mouse parallax. Maximum wow-per-effort — ~30 lines of JS or pure CSS. (Local tree line / roofline / skyline for landscaper, roofer, HVAC.)
2. **Foreground "curtain wipe" section transition** — a dark silhouette layer scrolling slower, wiping the bright hero into dark content, hiding the seam. High drama, trivial to implement.
3. **Letter-spaced gold-on-dark section headers + ribbon/badge CTA buttons** — near-zero effort; instantly premium, established-brand feel for pricing/service sections.

## Sources
- https://www.chartogne-taillet.com/en
- Studio Immersive Garden case study (Medium, Apr 15 2022); Awwwards entries for the site and its dot transition
- https://www.firewatchgame.com/
