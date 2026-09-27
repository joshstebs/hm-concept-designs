# Ollivere.co — interactive teardown

**Reviewed:** 2026-09-27 · **Live:** https://ollivere.co/
**Why it matters:** the #1 most-upvoted site (169 upvotes) in r/web_design's "most beautiful website" thread — "seriously cool animated dinosaur interactions. Scroll and enjoy the magic!"

## What it is
Portfolio of Martin Ollivere, freelance digital product/UX/branding designer (London + Melbourne). Sells: creative direction, UX/UI, branding, illustration/animation, Webflow builds. Headline promise: **"Great Design. No Nonsense."** Built in Webflow.

## Interaction model — the scroll-driven journey
One long vertical scroll (~11,000px). Scroll is a **timeline scrubber**, not a trigger — every animation is proportional to scroll position, so the user puppeteers the scene. Scrubbing back reverses everything.

1. **Hero:** giant serif "Great Design." on cream paper. A hand-drawn ink T-rex RUNS in from the right edge across the headline, lunges, and **BITES the word "Nonsense."** — blood splatter drawn at the bite. Simultaneously the background tweens cream → near-black charcoal. The brand promise acted out: the dinosaur eats the "nonsense" out of the tagline.
2. **Client logo marquee** — infinite-scrolling strip of 19 logos (PayPal, Sky, Bentley, Atlassian…).
3. **Skills train** — hand-drawn ink train ("TL;DR EXPRESS") with 10 carriages, each graffiti-labeled with a skill; vertical scroll drives it horizontally across the viewport.
4. **Things I do** — six services with hand-drawn doodle icons in the same ink style.
5. **Process** — four steps (Understand, Test, Organise, Refine) with project imagery revealing on scroll.
6. **Testimonials** — client quotes + embedded tweet praise cards.
7. **Work grid** — ~17–28 case-study cards. **Footer** — "Let's work together" CTA.

What makes it magical: (1) scroll-as-scrubber; (2) the joke is narrative and self-referential — the site's own tagline is what's eaten; (3) one consistent hand-drawn ink aesthetic across everything; (4) the background color journey gives the page "acts" like a film; (5) generous pacing — each set piece gets a tall section.

## Motion techniques (observed)
Webflow IX2 scroll-driven interactions + **Lottie (Bodymovin) SVG animations scrubbed by scroll** — the T-rex is a vector frame sequence (`data-autoplay="0"`), so it stays crisp and light. Blood splatter is part of the Lottie frames. Body background-color tween tied to scroll. Infinite logo marquee. **Key lesson: the "wow" comes from choreography, not heavy tech — no canvas, no WebGL, no sprite sheets.**

## Navigation, type, color, sound
Fixed top bar: hand-drawn logo left, hand-lettered Lottie "menu" button right → fullscreen dark overlay (Start Here / Work / Contact). Type: Lora (high-contrast serif) display + Lato body. Color: warm paper cream → charcoal black; black ink line art; blood-red used only for the bite. No sound.

## Steal-able ideas for trade businesses (wow-per-effort)
1. **Scroll-driven mascot that destroys the pain point** — a cartoon mascot (wrench-gator, piston-robot, soap-suds monster) scroll-scrubs across the hero and bites/scrubs/tows away the customer's pain words ("leaky pipes", "check-engine light"). One Lottie (~$50–150 commissioned) + lottie-web scrubbed by scroll, or a 12–24 frame SVG/PNG sequence. No WebGL needed.
2. **Scroll-scrubbed background color journey** — cream → smoky gray (the "problem") → bright white (the "solution/CTA"). Near-zero cost, huge cinematic feel, gives the page "acts."
3. **The promise acted out as page narrative** — problem → mascot destroys problem → proof → CTA. Copywriting + choreography, not tech. Free to implement.
4. **Horizontal "service train/convoy"** — a plumber's van or row of toolboxes driving horizontally as the user scrolls vertically, each trailer labeled with a service. Sticky section + translateX on scroll progress (~20 lines JS).
5. **Hand-drawn doodle icon system + Lottie micro-interactions** — one consistent sketchy line-art set for core services, animated menu button, animated dividers. Figma → free Lottie plugin.

Bonus cheap wins on display: infinite marquee of supplier/trust logos, testimonial cards styled like social posts, one enormous serif headline with minimal nav chrome — confidence reads as quality.

## Caveat
Endless scrolling needs care — keep the conversion path (call/form) reachable without finishing the journey. The Reddit thread's own warning applies: if it's "better on desktop," the mobile/touch story must still work.
