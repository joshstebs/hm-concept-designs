# OXMAN website teardown

**Reviewed:** 2026-09-27  
**Live site:** https://www.oxman.com/  
**Primary studio case study:** https://area17.com/clients/oxman  
**Independent design writeup:** https://www.commarts.com/webpicks/oxman

## Why this is a useful benchmark

OXMAN is a strong reference for editorial, research-led, and high-concept sites because the interaction is tied to a worldview. The site does not merely animate a brochure; it reveals a system: mission → concepts → work → evidence. Its design system is intentionally restrained so the research, photography, film, and diagrams carry the drama.

For Harbour & Main concepts, use OXMAN as a lesson in narrative control and visual restraint—not as a literal template.

## What the live site does

### Navigation and structure

- Minimal fixed navigation with a small number of destinations: Mission, Company, Work, Careers, and Contact.
- Active destination is visibly marked.
- The homepage behaves like a scroll narrative rather than a conventional service grid.
- The story moves through three conceptual modules—Coproduction, Cohabitation, and Communication—before transitioning to Work.
- Work is organized into current work, past/present work, projects, and platforms.
- Project pages follow a repeatable editorial structure: thesis, position/problem, platform/method, process, application, evidence, credits, and next project.

### Interaction patterns

- Full-viewport muted video introduces the experience.
- Question-led modules use short, directional links such as “Enter.”
- Scroll position changes the relationship between text and media.
- Project rows reveal additional media through hover and interaction.
- Detail pages mix prose, metrics, diagrams, image sequences, video, and interactive states.
- Some controls open overlays/lightboxes with comparative information.
- The contact form segments intent before collecting details: collaboration, press, careers, investors.
- Careers are presented as structured records rather than a wall of prose.

### Visual system

- Black-and-white foundation, with colour largely supplied by photography and video.
- Precise grid, hairline rules, circular motifs, and technical diagrams.
- Very large, light-weight display type contrasted with small metadata and explanatory copy.
- Outlined project names create a second visual layer without adding more colour.
- Documentary footage is treated as content and proof, not generic decoration.
- Motion is present but controlled: ambient video, scroll-linked transitions, overlays, and reveal moments.

Communication Arts describes the site as a precise black-and-white grid designed to animate evocative project imagery, with technical graphics and hidden interactive surprises. AREA 17 identifies the work as a brand and website system for a nature-centric design practice.

## Reusable translation for a service business

| OXMAN pattern | Small-business translation |
|---|---|
| Fixed minimal navigation | Compact header with 4–6 links and persistent “Book now” or “Get a quote” |
| Question-led modules | “Need an emergency repair?” / “Planning a full replacement?” / “Need a maintenance plan?” |
| Full-screen video | One short, compressed real-work clip or a still with a motion fallback |
| Editorial project page | Customer problem → approach → work completed → proof → next step |
| Progressive disclosure | Accordions or modal panels for FAQs, technical detail, process diagrams |
| Project taxonomy | Group services by customer outcome, not internal jargon |
| Technical proof graphics | One useful before/after, timeline, measurement, or process diagram |
| Intent-segmented contact | Repair, quote, maintenance, commercial, existing customer |
| Hairlines and restraint | Use spacing, rules, and alignment; keep type heavier and more readable |
| Directional CTAs | “See the work,” “Explore the process,” “View the result” |

## What to borrow

1. One narrative idea per viewport.
2. A small, memorable interaction vocabulary repeated consistently.
3. A repeatable case-study structure.
4. Real evidence embedded beside the claim.
5. Visual restraint: let one image, one headline, and one action do the work.
6. Progressive disclosure for depth without forcing every visitor through it.
7. Navigation that remains available without taking over the screen.

## What not to copy

- Abstract invented terminology that hides what the business actually sells.
- Hover-only content with no keyboard or touch equivalent.
- Thin text over moving images without contrast testing.
- Long research pages that bury the contact action.
- A custom CMS/interaction framework when a static or lightweight React implementation is enough.
- Extensive video, diagrams, and responsive variants without an asset and maintenance plan.
- Autoplay and scroll choreography that becomes the only way to access content.

## Recommended Harbour & Main version

For a trade-business page, use this lighter sequence:

1. Utility bar: service area, phone, one primary CTA.
2. Hero: one real image or short, muted clip, plain-language promise, one CTA.
3. Three question-led service cards.
4. Trust band: only sourced numbers or proof.
5. One before/after or case-study sequence.
6. Three-step process.
7. FAQ/progressive detail.
8. Segmented contact form and tap-to-call fallback.

The interaction should answer a customer question, expose proof, or reduce uncertainty. If it only makes the page move, remove it.

## Technical reality

AREA 17 reports that the original OXMAN site uses Laravel, Twill CMS, Blade templates, SCSS, custom JavaScript behaviours, and GitLab CI/CD. That is a custom production system, not the default architecture for a local service template.

Our default should be semantic HTML or server-rendered React, CSS transitions, a small client boundary for real interaction, and only the minimum motion library required by the concept.

## Risks to test

- Clarity before delight.
- Keyboard and touch equivalents for every hover interaction.
- Reduced-motion mode with static media and instant state changes.
- LCP and video download cost on mobile.
- Text contrast over footage.
- Whether the CTA remains visible and understandable after several screens.
- Whether the design still works when only one real photo is available.

## Sources

- https://www.oxman.com/
- https://www.oxman.com/mission
- https://www.oxman.com/work
- https://www.oxman.com/company
- https://www.oxman.com/projects/eden
- https://area17.com/clients/oxman
- https://www.commarts.com/webpicks/oxman
