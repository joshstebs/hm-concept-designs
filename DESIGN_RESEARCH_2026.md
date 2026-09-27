# 2026 interactive design brief for all concept-site agents

This is the shared design brief for agents working in hm-concept-designs.

## Goal

Create concept pages that feel authored, visually distinctive, and emotionally memorable while remaining easy to understand, fast on a phone, source-disciplined, and useful to the business owner.

The target is not “maximum animation.” The target is a clear story with one or two memorable interactive moments.

## The design formula

**Clear promise → strong visual world → guided discovery → proof → low-friction action**

A page should answer, in order:

1. What does this business do?
2. Who is it for and where does it work?
3. Why should I trust it?
4. What should I do next?

## What to study

Read these before creating or revising a concept:

- DESIGN_PLAYBOOK.md
- teardowns/oxman-teardown.md
- teardowns/interactive-reference-sites.md
- teardowns/interaction-implementation.md

Use the source links in those files to inspect the live references directly.

## Choose one visual direction

Pick one direction deliberately; do not blend every trend into one page.

### Editorial craft

- Near-monochrome palette.
- Full-bleed image or film.
- Hairline rules and oversized type.
- Question-led sections.
- Proof presented like a case study.

Best reference: OXMAN.

### Warm premium

- Deep neutral base.
- One warm accent.
- Real job photography.
- Quiet reveals and generous spacing.
- Strong, readable display type.

Best references: Leica, NCOA, Essential.

### Expressive utility

- Bold brand colour.
- Strong service picker or configurator.
- Animated UI that explains the service.
- Immediate task paths.

Best references: Webex, Stripe, Linear.

### Human documentary

- People, hands, tools, and process.
- Short chapters.
- Before/after proof.
- Captioned video or audio where useful.

Best references: National Geographic / Bear’s-Eye View, Essential, Wildlife Society.

### Playful signature

- One memorable character, object, cursor, or visual reaction.
- Simple surrounding layout.
- Interaction reinforces the brand, not random decoration.

Best references: Ollivere, Dogstudio, Teenage Engineering.

## Interaction patterns to prefer

Choose one signature pattern and support it well:

- Service-picker pills that swap a photo and description.
- Before/after image scrubber.
- Horizontal card rail with snap scrolling.
- Scroll-revealed process steps.
- Count-up stats only when the numbers are sourced.
- Cursor/hover response with keyboard/focus equivalent.
- Short muted job video with pause and poster fallback.
- Accordion or modal for detail-heavy FAQs.
- Guided mini-configurator only when its recommendation is real and useful.

## Interaction patterns to avoid by default

- Full-page scroll hijacking.
- Multiple competing hero sliders.
- Hover-only content.
- Decorative 3D/WebGL with no content purpose.
- Long pages where the CTA appears only at the bottom.
- Infinite or endless scrolling for ordinary service pages.
- Made-up stats, reviews, awards, guarantees, prices, or outcomes.
- Motion that hides or delays meaningful content.

## Page recipe

1. Concept banner.
2. Compact header with service area, phone, and one primary CTA.
3. Hero with one strong real image or short clip.
4. Three customer-outcome service modules.
5. Trust/proof band from sourced facts only.
6. Services or recent work rail.
7. Before/after or case-study proof.
8. Three-step “how it works.”
9. FAQ/progressive detail.
10. Segmented lead form and tap-to-call fallback.
11. Footer with source-safe business information.

## Acceptance checklist

Before calling a concept complete, verify:

### Visual

- It has one obvious visual idea, not a pile of effects.
- The first viewport is readable and branded without scrolling.
- Type hierarchy is intentional.
- Imagery is real and source-appropriate.
- Colour is disciplined.
- The CTA is visible without competing with the headline.

### Interaction

- The signature interaction is discoverable.
- The same information is available without hover.
- Keyboard focus works.
- Touch works.
- Reduced motion works.
- Media failure leaves a usable layout.
- Every animation supports a story, task, or state change.

### Conversion

- The business and service area are clear.
- Proof appears before the ask.
- Phone number is a real tel: link.
- Form intent is easy to understand.
- The page never invents commercial claims.

### Performance

- Hero/LCP media is prioritized.
- Below-fold media is lazy-loaded.
- Dimensions prevent layout shift.
- No unnecessary library is loaded.
- The page is tested on a phone and slow connection.

## Agent prompt

Use this when assigning work to another design agent:

> Build or revise this concept as a source-disciplined, mobile-first experience with one clear visual direction and one signature interaction. Start from the business facts in _research/pages/{slug}.md; do not invent claims. Explain the intended user journey in one sentence. Keep the first viewport clear, put proof before the form, and keep the primary CTA obvious. Use progressive enhancement: semantic content first, then motion. Provide static, touch, keyboard, and reduced-motion states for every interactive feature. Prefer CSS/IntersectionObserver/native scrolling; use a library only when it materially improves the interaction. Before finishing, run through the acceptance checklist above and report what you tested.

## Final standard

A polished page is not the page with the most motion. It is the page where typography, imagery, interaction, content, and conversion all feel like the same idea.
