# Interaction Library, Jungik Lee (FWA of the Day, Oct 22, 2026)

- **Reviewed:** 2026-11-01 (page-text review plus browser-task tab evidence; see Caveat)
- **Live URL:** https://library.jjangik.kr
- **Award:** FWA of the Day, Oct 22 2026, 83 points, by Jungik Lee
- **Why it matters:** Not a portfolio case study, but a shelf of small interaction experiments the author built in spare moments and finally gathered in one place. The stealable part is the shelf model itself: click a page to open a full-screen demo, press Esc to put it back, every demo on its own hash URL. For a trade business, that is the shape of a "try it" tools page: small single-purpose demos instead of one big configurator.

## Interaction model

- **Homepage intro, quoted from the page:** "Whenever I had a spare moment, I built small samples of interactions I wanted to try, the way you jot ideas in a notebook. None of them made it into a real product; they just sat on my server. So I gathered a few and gave them a shelf: an interaction library."
- **A "The samples" shelf section** lists the demos. The page's own instruction for browsing is: "Click the page to open it · Esc puts it back."
- **Samples open as full pages on hash URLs.** During the live browser review, tabs were observed on sample URLs https://library.jjangik.kr/#magnify and https://library.jjangik.kr/#bend, which confirms the hash-per-sample routing. What each sample does when interacted with was NOT observed in this pass and is not described here.
- **Contact section, quoted:** "Hello. I'm a designer with a keen interest in interaction, and in building it." Copyright line: "Copyright © Jungik Lee. All rights reserved."

## Motion techniques

- None claimed. The samples are interaction demos by definition, but their individual techniques, animation styles, and motion dependencies were not observed in this pass. Nothing about a specific sample's behavior is asserted in this teardown.

## Typography, color, navigation

- Navigation is the shelf itself: open a sample from the shelf, Esc to return. No menu structure was visible in the page text.
- Typography and color were not captured by text review and are not claimed here.

## Stealable mechanics for trade businesses (in ranked order, highest wow-per-effort first)

- **Try-it shelf of small tools.** One page holding several single-purpose demos: a cost estimator, a service picker ("what's that noise?"), a size finder, a booking checker. Each opens full-screen, Esc or back returns to the shelf. Small tools get tried; big configurators get abandoned. Effort: LOW to MEDIUM, one tiny tool at a time.
- **Hash URL per demo.** Every demo deep-linkable and shareable (#magnify pattern). A plumber can text a customer "try this link" for one specific tool instead of the whole tools page. Effort: LOW.
- **One-line instruction as the whole onboarding.** "Click the page to open it, Esc puts it back" replaces tutorial overlays, coach marks, and modal tours. Trade version: one line above the shelf, nothing else. Effort: LOW.
- **Esc-to-close as a first-class control.** Every overlay and demo gets a keyboard exit, not just an X button. Effort: LOW, and it is an accessibility win as well as a usability one.
- **Notebook framing as a trust device.** "Small samples built in spare moments" is honest about what the page is, and that honesty is part of its charm. Trade version: "small tools we built for homeowners" framing for a tools page, instead of pretending a quote calculator is a full product. Effort: LOW, copy only.

## What NOT to copy

- A shelf with no descriptions. The text review showed no sample descriptions, so a visitor cannot tell what a sample does before opening it. On a trade tools page, every tool needs one plain line saying what it does and what the visitor gets.
- Demos as the only path to contact. A tools page must keep tap-to-call and the quote form one tap away from every demo, not buried behind Esc and a shelf.
- Experiments with no fallback. Every demo needs a static equivalent (a table, a phone number, a form) for visitors whose device, browser, or motion settings cannot run it.
- The "none of them made it into a real product" framing for client work. It charms on a personal shelf; on a business site it reads as unfinished. Frame business tools as built for customers, not as leftovers.

## Caveat

- Individual sample behaviors, typography, color, mobile and touch behavior, and reduced-motion handling were NOT verified in this pass. A live browser review task opened the #magnify and #bend samples, but its written report was not delivered before this run closed, so no sample is described by behavior here. Treat this teardown as a structural review of the shelf model, not a sample-by-sample review. The shelf model, the open/Esc instruction, and the two sample slugs are verified; everything else about the samples is unconfirmed.

## Sources

- FWA homepage listing: FWA of the Day, Oct 22 2026, 83 points, "Interaction Library" by Jungik Lee, launch link library.jjangik.kr
- Live page text review 2026-11-01 of https://library.jjangik.kr (intro, "The samples" section, open/Esc instruction, contact)
- Live browser review tabs observed 2026-11-01: https://library.jjangik.kr/#magnify and https://library.jjangik.kr/#bend
