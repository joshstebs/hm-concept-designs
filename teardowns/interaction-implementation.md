# Engineering guide for polished interactive sites

**Reviewed:** 2026-09-27  
**Default target:** lightweight Next.js/React or self-contained HTML concepts with progressive enhancement.

## Core rule

Render a complete, usable page first. Add motion after the content, navigation, buttons, and forms work without it.

This keeps the site resilient when JavaScript fails, a browser lacks a newer API, the user prefers reduced motion, media fails, or the device is slow.

## Recommended stack

| Need | Default | Use an alternative when |
|---|---|---|
| Layout and states | CSS transitions/keyframes | Use Web Animations API for imperative/cancellable motion |
| Scroll reveals | IntersectionObserver or Motion whileInView | Use GSAP only for complex, pinned, scrubbed timelines |
| Scroll-linked effects | CSS scroll-driven animations where supported | Use Motion useScroll or GSAP for richer React choreography |
| Smooth scrolling | Native scrolling | Use Lenis only when the experience truly depends on synchronization |
| Images | next/image with accurate sizes | Use picture for art direction or alternate mobile/reduced-motion media |
| Video | Native video with poster, dimensions, captions, and controls | Use an external embed only when the hosted platform is required |
| Loading | Server components, dynamic imports, Suspense | Avoid shipping animation code to routes that do not use it |

Useful official references:

- Motion React scroll animation: https://motion.dev/docs/react-scroll-animations
- Motion useScroll: https://motion.dev/docs/react-use-scroll
- MDN scroll-driven animations: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations
- MDN reduced motion: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/prefers-reduced-motion
- web.dev performance: https://web.dev/performance
- web.dev LCP: https://web.dev/articles/optimize-lcp
- web.dev responsive images: https://web.dev/learn/images/performance-issues
- W3C WCAG 2.2: https://www.w3.org/TR/WCAG22/

## Implementation rules

### 1. Keep the no-JavaScript baseline complete

- Use semantic headings, landmarks, links, buttons, forms, and lists.
- Keep the logical DOM order equal to the reading and keyboard order.
- Never hide meaningful content until an animation finishes.
- Never make a CTA depend on hydration or a scroll callback.
- Use real links and buttons, not clickable divs.
- Keep focus visible and preserve keyboard access.

### 2. Choose the least powerful motion API

- CSS transition: hover, focus, pressed, expanded, and selected states.
- CSS keyframes: small entrances or simple loops.
- IntersectionObserver: reveal-on-entry and lazy-loading triggers.
- Motion: component-level React animation and viewport-triggered effects.
- GSAP: pinned sections, scrubbed timelines, sequencing, and complex breakpoint setup.
- WebGL/Three.js: only when the 3D scene is the content, not because a template needs wow.

Do not install or initialize Motion, GSAP, Lenis, and WebGL globally. Pick the smallest tool per route.

### 3. Prefer native scrolling

Do not hijack scroll for a basic reveal. Let the browser scroll normally, then react to progress or visibility.

- Never call React state on every scroll tick.
- If JavaScript tracks scroll, use a motion value or requestAnimationFrame.
- Animate transform and opacity first.
- Avoid continuously animating top, width, height, margins, or other layout properties.
- Keep parallax distances small.
- Provide a vertical mobile fallback for pinned or horizontal scenes.
- Recalculate triggers after fonts, images, dynamic content, orientation, and breakpoint changes.

### 4. Treat reduced motion as a design variant

At minimum:

~~~css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 1ms !important;
    transition-duration: 1ms !important;
    scroll-behavior: auto !important;
  }

  .parallax,
  .scroll-timeline-effect {
    animation: none !important;
    transform: none !important;
  }
}
~~~

For JavaScript, query and listen for changes:

~~~ts
const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)");
~~~

In reduced-motion mode:

- Remove parallax, zooming, spinning, large translations, and decorative autoplay.
- Keep essential state changes understandable with instant transitions or colour changes.
- Prefer a static poster image over decorative video.
- Test changing the operating-system preference while the page is open.
- Default to the usable static experience when support is uncertain.

### 5. Protect Core Web Vitals

Use these practical 75th-percentile targets:

- LCP ≤ 2.5 seconds.
- INP ≤ 200 milliseconds.
- CLS ≤ 0.1.

Rules:

- Do not lazy-load the hero/LCP image.
- Give images, videos, iframes, and embeds stable dimensions or aspect-ratio.
- Use accurate sizes on responsive images.
- Lazy-load below-the-fold media.
- Reserve space before media loads.
- Keep the initial client bundle small.
- Dynamically load animation code only where used.
- Keep event handlers short and break up long tasks.
- Use will-change narrowly; never add it to every animated element.
- Test on a mid-range phone and a slow connection, not just a desktop.

### 6. Video and media policy

- Autoplay only when muted, inline, and genuinely decorative.
- Provide poster, dimensions/aspect ratio, and a fallback image.
- Add captions with track kind captions when speech is present.
- Provide a visible pause/control path for autoplaying video.
- Use preload metadata for noncritical video.
- Pause or unload offscreen/background-tab video when practical.
- Use a static image or paused poster for reduced-motion users.

### 7. Responsive behaviour must change the interaction model

Mobile is not a smaller desktop.

- Replace hover-only affordances with tap/focus equivalents.
- Use hover/pointer media queries before relying on hover.
- Reduce the number of simultaneously moving elements on mobile.
- Avoid body scroll locking except for a real modal.
- Preserve native touch scrolling.
- Test short viewport heights, landscape phones, safe-area insets, virtual keyboards, slow CPUs, and touch-only devices.

### 8. Interaction component acceptance criteria

Every interactive component must answer:

- What user task or story does this interaction serve?
- What is the static state?
- What is the reduced-motion state?
- What happens on keyboard focus?
- What happens on touch/no-hover devices?
- What happens if JavaScript or media fails?
- Is the interaction discoverable without a tutorial?
- Does it make the next action clearer or faster?

## Anti-patterns

- Global smooth-scroll hijacking.
- One giant client component around the entire app.
- Shipping multiple motion systems by default.
- Raw scroll listeners that read layout and set React state every frame.
- Animating layout properties across large DOM trees.
- will-change on hundreds of elements.
- Hiding all content until JavaScript runs.
- Lazy-loading the hero image.
- Images/video without reserved dimensions.
- Unmuted autoplay.
- Video without captions or poster.
- Desktop-only pinned narratives with no mobile/reduced-motion fallback.
- Removing focus outlines.
- Hover-only content.
- Decorative animation that competes with phone/booking CTAs.

## Practical Harbour & Main motion budget

Per concept page, default to:

- 1 hero motion device: still, short video, or subtle reveal.
- 1 signature interaction: service picker, before/after scrubber, horizontal rail, or cursor response.
- 2–4 families of small scroll reveals.
- 0 global scroll hijack.
- 0 required WebGL unless the concept specifically proves the idea.
- 1 visible pause control for any autoplaying media.
- 1 full static/reduced-motion path.

This creates polish without turning every local-business page into a fragile experiment.
