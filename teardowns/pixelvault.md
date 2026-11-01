# PixelVault, Harshit Kumar Sahu and Karan Chouhan (FWA of the Day, Oct 25, 2026)

- **Reviewed:** 2026-11-01 (live browser review on desktop plus page-text review; see Caveat)
- **Live URL:** https://pixelvault.fit/
- **Award:** FWA of the Day, Oct 25 2026, 83 points, by Harshit Kumar Sahu and Karan Chouhan
- **Why it matters:** A real two-product store where the fancy feature (3D inspection, AR placement) sits on top of a complete text page, never instead of it. The shop page tells visitors to open a jacket in 3D to see its price, description, materials, care, and size guide, and the product pages carry all of that as plain text anyway. That ordering, full spec page first and viewer second, is the lesson for trade sites with visual products: garage doors, fixtures, finishes, and equipment options should all work this way.

## Interaction model

- **Homepage (desktop, observed live):** black background, a white horse logo centered at the top, small mono VAULT STATUS readouts on the sides (session date, timestamp, assets loaded, display size, browser client, market year 2047), and a rotating presentation of black jacket figures on headless mannequins in the center, with a red pixel and halftone burst frame at the edges. Top controls read as the brand mark, SOUND ON, SHOP, PLAYGROUND, and CONTACT at the bottom right. A yellow FWA Site of the Day ribbon and white Awwwards Winner and Honors badges sit at the edges. The framing pitches the store as an immersive creative marketplace from 2047. Accessible text states there are two jackets, every jacket can be turned and inspected in 3D and placed at life size in AR on iPhone or Android, with renders and videos in the Playground and questions handled by email.
- **Shop page:** heading for shopping faux leather jackets, stating 2 jackets in black faux leather in sizes S, M, L, XL, and XXL, with an instruction to open any of them in 3D to see the price and details. The two products are presented as floating 3D jacket figures on black, not as a conventional grid of photo cards, with a faint grid and reticle overlay and corner marks. The products are the Vanta Moto Jacket at $140.00 and the Retro Forge Jacket at $158.00.
- **Vanta Moto Jacket product page (verified in detail):** a large central 3D jacket figure (black, cropped moto jacket with asymmetrical zip, shown front-on, arms out), with product info on the left and purchase and size controls on the right, over a black, grainy, terminal-style background with faint oversized ghost type behind the model.
  - Left column: product name, Ref. 002, $140.00 in red, an expandable DESCRIPTION section, and an expandable MATERIAL section (75% PU faux leather, 25% polyester).
  - Right column: a FIND YOUR SIZE control, SIZES with S, M, L, XL, XXL (M shown in red in screenshots), a BUY NOW button (not clicked, per the review assignment), and below it a 2 by 2 grid of four small flat photos of the jacket on a model.
  - Below the model: a barcode graphic and a TAP TO VIEW IN AR control.
  - Article text repeats the same facts plus: black faux leather moto jacket, $140.00, in stock in sizes S to XXL, material 75% PU faux leather and 25% polyester, Reference 002, care instructions (do not machine wash, wipe clean with a damp cloth, do not bleach, do not tumble dry, store cool and dry away from direct sunlight), a garment measurement table in centimetres (shoulder width, chest, body length, sleeve length for S to XXL), an FAQ section (what it is made of, how to care for it, what sizes, can it be tried on before buying, answered yes through AR at life size in the customer's own room on iPhone or Android), and a See all jackets link.
- **Retro Forge Jacket product page:** the identical template, with black faux leather bomber jacket, $158.00, in stock in sizes S to XXL, Ref. 001, Type Bomber Jacket, the same 75% and 25% material, the same care list, the same size range and measurement table, and the same TAP TO VIEW IN AR and BUY NOW controls. Its central model is a black bomber with a quilted and hexagonal texture and striped sleeve detail.
- **Price display:** price is shown three ways and is never hidden behind the 3D view: in the intro line, in the Details list, and in large red type beside the 3D model. Availability is stated as In stock in text.
- **3D and AR presentation:** 3D is the default hero on home, shop, and product pages. The jacket is a real-time model, not a photo carousel. AR is a secondary, clearly labeled action (TAP TO VIEW IN AR under the model, plus an in-text AR link) for iPhone and Android at life size in the customer's own room. AR was not launched in review because it requires a phone camera and AR viewer. Dragging and rotating the 3D jacket was not verified, because product-page clicks hit the same busy-page limitation seen on Body Layout.
- **Playground page:** heading and a pitch about the brand world in a WebGL slideshow, a Ready to wear one line, a Shop the jackets link, and a WHEEL and GRID toggle control. Its visual layer was still loading at capture, so its slideshow content is reported as not verified beyond the heading and controls.
- **No cart, checkout, or payment step was entered.** BUY NOW was not clicked.

## Motion techniques

- Continuous 3D rotation of jacket figures, a red pixel-dissolve and halftone frame that pulses at the edges, film grain, and mono terminal-style readouts that update (session date and time). Page transitions include a white flash and fade in the review browser.

## Usability without 3D

- Substantially yes. The store is fully readable and shoppable in its accessible layer without the 3D model: product names, prices, stock status, sizes, materials, care, measurements, FAQs, AR links, and email contact are all present as text, and the product pages include small flat photos in addition to the 3D figure. What would be lost without 3D or AR is the inspection experience (turning the jacket, seeing sheen and fit on a figure), not the ability to identify, price, size, or contact the seller. The one weakness is that the shop's visual presentation is 3D-first: if the WebGL layer fails, the shop page's visual grid is far less clear than its text list.

## Typography, color, navigation

- Dominant type is small, uppercase, mono and terminal-style text for labels and status readouts, contrasted with very large, faint, ghosted product names behind the 3D models and clean sans product titles and prices. Price is the only strong color accent in red on black; the rest is black, white, grey grain, and the red pixel burst at the frame edges. A white horse logo is the brand mark. No specific font names were exposed, so none are claimed.
- Navigation is tiny and flat: Home to Shop to Product (Vanta or Retro Forge) and back through breadcrumbs or See all jackets, plus Playground as a separate brand-showcase branch, and CONTACT and email as the support route. No categories, search, account, or cart navigation was visible in the accessible controls.

## Mobile and touch behavior

- Not verified at phone width, because the review tools had no viewport resize control. Touch cues are explicit, however: TAP TO VIEW IN AR is written for tap, size letters S to XXL are presented as individual tap targets, and BUY NOW is a single large tap action. The home and shop 3D carousel is mouse and drag oriented in concept and would need a swipe equivalent on touch, which was not verified. The small mono status text and edge badges are the elements most likely to become cramped or unreadable on a narrow screen if not enlarged; that is an inference from their desktop size, not a verified phone result.
- No reduced-motion toggle was found in the accessible controls. SOUND ON is a sound toggle, not a motion toggle.

## Stealable mechanics for trade businesses (in ranked order, highest wow-per-effort first)

- **Product-page split that never hides the facts.** Left side: name, reference, price in a contrasting color, expandable description and materials. Right side: option picker plus a single primary action. Trade version: left side has the job, flat or from price, and what is included; right side has an option picker (standard or premium, same-day) plus a Book this job action, with the price always visible, never behind a gallery.
- **Measurement and spec table in plain units.** The centimetre garment table is the model. Trade version: a what-fits and what-to-measure table (water-heater sizes, drain diameters, room sizes) that lets a customer self-qualify before calling, reducing wrong-booking calls.
- **Short FAQ directly on the service page, in the customer's words.** How long will it take, do I need to be home, what does the price include, what if it breaks again, instead of a separate FAQ page nobody visits.
- **See-it-in-a-real-home photo strip.** Four small real-job photos beside the main image, exactly like the 2 by 2 photo grid next to the 3D model, so the customer sees the finished job in context, not just a product shot.
- **Terminal and status-style microcopy for trust, used sparingly.** A small, honest status line (In stock, Next availability today, Serving a named town) in mono uppercase at the top of a service page, never a fake live counter.

## What NOT to copy

- A 3D or WebGL model as the only way to see the product or price.
- Tiny mono status text for anything a customer must read (price, phone, hours).
- A sound-on-by-default experience or a flashing pixel frame on a trade site. A customer with a leak or no heat needs calm, fast, and legible, not a futuristic atmosphere.
- BUY NOW as the only action. A trade site needs Call now and Book a visit alongside any quote or booking button.
- A store with email as the only contact. Fine for a two-person jacket shop; a trade business needs tap-to-call next to every price.

## Caveat

- Not verified in this pass: phone-width layout, AR on an actual phone, dragging and rotating the 3D jacket, Playground slideshow content, and font names. No reduced-motion toggle was found. Verified live on desktop: homepage presentation, shop structure, both product page templates with prices, sizes, materials, care, measurement tables, FAQs, and AR labels, plus the text-layer fallback that keeps the store usable without 3D. Prices are in USD as observed on 2026-11-01 ($140.00 Vanta Moto Jacket, $158.00 Retro Forge Jacket).

## Sources

- FWA homepage listing: FWA of the Day, Oct 25 2026, 83 points, PixelVault by Harshit Kumar Sahu and Karan Chouhan, launch link www.pixelvault.fit
- Live browser review 2026-11-01 (9:45 to 10:23 AM EST session covering all three sites) and page-text review of https://pixelvault.fit/, https://www.pixelvault.fit/shop, and https://www.pixelvault.fit/shop/vanta-moto-jacket
