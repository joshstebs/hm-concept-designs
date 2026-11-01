# Body Layout, DxL Agency (FWA of the Day, Oct 28, 2026)

- **Reviewed:** 2026-11-01 (full page-text review plus live browser review; canvas behavior limited, see Caveat)
- **Live URL:** https://yourinsides.com/
- **Award:** FWA of the Day, Oct 28 2026, 83 points, by DxL Agency
- **Why it matters:** An educational site that takes the whole human body apart and lays it on the table as 34 cards, each one in plain language with a warning signal and three memorable stats. The card formula is the steal: it turns a confusing system into a set of matchable symptoms. For a trade business, the same formula turns "which service do I need?" into "find your symptom, get your service."

## Interaction model

- **Start view (labels observed live):** a title link back to the start, a tagline about the body talking and how to listen, a Parts nav marked as 34 parts at real size, a CLICK TO EXPLORE button, Previous part and Next part arrows, and a Table bar with Previous, a collapsed BODY popup, Next, and a VOICE OFF toggle. A BACK ESC control and a LAYING OUT status line are also present.
- **These canvas controls were visible but could not be clicked in the review browser** (the page repeatedly reported busy), despite retries in fresh tabs. Their behavior is therefore described from their labels, not confirmed by clicking. The intended flow from the labels is: enter through CLICK TO EXPLORE, step through parts with the arrows, jump to a part through the BODY popup, go back with BACK ESC, and toggle voice with VOICE OFF.
- **In the accessible layer, the site is a sequential card list** under a flat-lay heading, with all 34 parts side by side at real size. Whether a visual flat-lay diagram arrangement exists beyond this list could not be verified, because the canvas controls would not respond.
- **No search or filter control was visible.** Grouping is by body system, stated on each card. Eight systems appear: integumentary, nervous, respiratory, circulatory and lymphatic, digestive, urinary, skeletal, and endocrine, with digestive and skeletal the largest groups.
- **Every card has the same five parts:**
  - Card number and system, for example Card 001 of 034, integumentary system, through Card 034 of 034.
  - A plain name plus a playful tag name, for example Skin is Dermadon, Brain is Cerebrax, Lungs is Bellows, Heart is Thumpra, Appendix is Tagalong, and Aorta and vena cava is Highway.
  - One plain-language paragraph explaining what the part does.
  - One watch-for signal line, for example changing moles for skin, stroke signs for brain, and heart attack warning signs for heart.
  - Exactly three stats, for example skin at about 2 square metres surface, about 4 kg weight, and 4 to 6 weeks to renew the outer layer; heart at about 300 g weight, 100,000 beats a day, and about 7,000 litres pumped a day; kidneys at about 180 litres filtered a day, 1 to 2 litres of urine a day, and 2 times 1 million nephrons.
  - A link out to NHS guidance on every card.
- **Closing and credits:** a closing section titled Back in one piece, followed by credits naming BodyParts3D and the Database Center for Life Science, lungs from Z-Anatomy, a note that artwork was modified and recoloured, and NHS signals.
- **No booking, form, or purchase flow exists on the page.** Its only job is teaching, and its only exit is the NHS link per card.

## Motion techniques

- Scroll effects, card transitions, and voice behavior could not be verified, because the interactive layer would not respond in the review browser. What is verified is that the content does not depend on motion: all 34 explanations, stats, and NHS links are present as plain text and remain usable without animation.

## Typography, color, navigation

- Font names were not exposed in the accessible view and are not claimed here. The visible structure is large headings, numbered card headings, and short stat lines. Screenshots in the review browser rendered largely dark, so no palette is claimed beyond that limitation.
- Navigation is a single sequence: intro, 34 numbered cards in fixed order, closing section, credits. The Parts and Table bar is the only persistent navigation seen, with previous/next stepping and a BODY jump control.

## Stealable mechanics for trade businesses (in ranked order, highest wow-per-effort first)

- **Symptom card with three stats plus one warning signal.** A furnace, drain, or brake job card with three plain numbers (typical cost range, time, lifespan) plus one call-now-if-you-see signal. Very cheap in plain HTML and CSS, instantly trustworthy.
- **Numbered, plain-name service cards with a memorable tag.** Service 03 of 08, Drain Clearing, with a short human description and a nickname, gives a small business a catalog that feels curated, not generic.
- **Fixed previous/next plus jump bar on long pages.** A Previous control, a service menu, and a Next control pinned on long service pages, so a phone visitor never has to scroll back to the top.
- **One-line plain promise above the catalog.** A single sentence stating the deal (every job priced and explained before work starts), followed directly by the catalog, with no hero carousel needed.
- **One authority link per card.** Each card links out to a single trusted source (manufacturer, code body, or rebate program) instead of a generic learn-more page.

## What NOT to copy

- A heavy canvas flat lay as the only way to browse. In live review it blocked even basic clicking, which is a warning in itself.
- Medical-style warning language on a trade site. Call-now signals must stay factual and local (leak, smell, no heat, no brakes), never presented as diagnosis or a guaranteed quote.
- All 34 cards. A homeowner does not have 34 systems. Trim to the 6 to 10 systems they actually own, or the scroll becomes a chore.
- A page with no booking path. Body Layout has no conversion goal, so it can end on a closing line. A trade page must keep tap-to-call sticky above the scroll, or the teaching never converts.
- Hiding the card list behind a diagram. If a visual overview exists, it must not be the only way to reach a card. Every card needs a text link.

## Caveat

- Not verified in this pass: phone-width layout (the review tools had no viewport resize control), the animated flat-lay view and canvas controls (visible, but clicks failed with the page busy), voice behavior, font names, and palette. No reduced-motion toggle was found in the accessible controls. Verified: the full text layer, all 34 cards, the nav labels, the card format, and the closing and credits.

## Sources

- FWA homepage listing: FWA of the Day, Oct 28 2026, 83 points, Body Layout by DxL Agency, launch link yourinsides.com
- Live browser review 2026-11-01 (9:45 to 10:23 AM EST session covering all three sites) and full page-text review of https://yourinsides.com/
