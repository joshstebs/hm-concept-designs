# Interaction Library, Jungik Lee (FWA of the Day, Oct 22, 2026)

- **Reviewed:** 2026-11-01 (live browser review plus page-text review; see Caveat)
- **Live URL:** https://library.jjangik.kr
- **Award:** FWA of the Day, Oct 22 2026, 83 points, by Jungik Lee
- **Why it matters:** Not a portfolio case study, but a shelf of small interaction experiments the author built in spare moments and finally gathered in one place. The stealable part is the shelf model itself: click a page to open a full-screen demo, press Esc to put it back, every demo on its own hash URL. For a trade business, that is the shape of a "try it" tools page: small single-purpose demos instead of one big configurator.

## Interaction model

- **First view:** an illustrated room with a wooden bookcase under a hanging lamp, a window showing sky and mountains, and a large Interaction Library title on the right wall. The upper shelf holds upright book spines numbered 01 to 11. A persistent footer instruction tells visitors that clicking a page opens it and Esc puts it back.
- **The 11 samples:** 01 Drag (infinite 2D grid), 02 Repel (cursor wake), 03 Skew (velocity reel), 04 Dive (depth scroll), 05 Magnify (index lens), 06 Bend (scroll bend), 07 Zoom (mosaic zoom), 08 Spin (spiral wind), 09 Throw (light table), 10 Draw (drawn line), 11 Strum (strung type).
- **Shelf navigation, verified live:** each sample is a book on the shelf. Clicking a book opens it full-screen. Pressing Esc (verified twice) or the circular close button at the top right of an open sample (labeled as putting it back) returns to the shelf and clears the sample from the URL. Sample URLs use hashes, for example #drag, #repel, #magnify, and #bend, which is also how the list links work.
- **Other controls:** About, Contact, a Library link back to the shelf, and a toggle for how the shelf is seen, with The shelf pressed by default and A list as the alternative. Switching from shelf to list view was not verified by a successful click, though the plain-text sample list was readable regardless. Each open sample shows its own one-line instruction centered at the bottom, which is the clearest navigation cue on the site.
- **No search, categories, or multi-page structure** beyond the 11 numbered samples.

## Samples tested in detail (4)

- **Drag.** Instruction in essence: drag in any direction, let go, and it glides on. A full-screen, rounded-corner photo grid on black with captions such as picture books, bookshop sign, iced latte, living room, and mural. Dragging left moved the grid with momentum and inertia and revealed new tiles (living room, fruit and glasses, gift card, window seat, paper cup, evening street, roof at dusk, wine shop). It feels endless in both directions, with no visible edge, pagination, or scroll bar.
- **Repel.** Instruction in essence: move to push, rest to open. A grid of bold graphic posters (Paper Boats, Room 12, A Small Hour, Low Tide Hotel, Understudy, Lanterns, Northbound, and more). Moving the cursor pushes neighboring posters aside like a wake. Resting on one poster enlarges it over the grid with its details visible (title, year, series note, edition number, dimensions), while surrounding posters shift away.
- **Magnify.** Instruction in essence: move over the index. A centered vertical text index on black (living room, gift card, big top, mural, white hall, sticker, bright window, Halloween, and more). Hovering one line makes it much larger and brighter, dims neighboring lines to grey, and reveals a photo beside the text. Moving away returns the list to uniform size. In the tested state this is a pure hover lens, not a click-to-open list.
- **Bend.** Instruction in essence: scroll, and speed bends the list. A sequential project list on a pale background. Scrolling advanced from the first project (Green shelves, bottles in rows under green light, with a wide photo) to the next (Painted sign, letters on old wooden boards). The scroll-to-next-project behavior is verified; the bend distortion itself was not clearly visible in still screenshots, so its amount is unverified. The sample's own description says the list bends with scroll speed and draws itself.

## Motion techniques

- Motion is the product here: momentum and inertia on Drag, cursor-wake displacement plus hover enlargement on Repel, hover magnification plus fade on Magnify, and scroll-velocity distortion on Bend. All settle with smooth easing rather than hard jumps.
- Usability without motion: the underlying content remains a list or grid of named items (photos, posters, index lines, projects) and would still be browsable as static images and text. But Repel's rest-to-open and Magnify's hover reveal would lose their main reveal mechanism on touch or keyboard without a tap alternative, which was not observed. The text sample list and the Esc and close controls help.

## Typography, color, navigation

- Shelf scene: warm wood browns, muted grey-green wall paneling, soft lamp light, cream and beige book spines with small vertical titles, and a window in blue sky tones.
- Sample screens are much starker: Drag and Magnify are black with white text and full-color photos; Repel posters are loud flat colors (strong blue, red-orange, yellow, green, pink, black) with very large bold sans type; Bend is pale cream and off-white with black bold titles and small grey captions. Overall: clean, large, geometric sans type. No specific font names were exposed, so none are claimed.
- Navigation is one metaphor: shelf (or list) to open sample to Esc or close button back to shelf, plus About, Contact, and Library.

## Mobile and touch behavior

- Not verified at phone width, because the review tools had no viewport resize control. Touch-relevant observations: Drag and Bend are naturally touch-friendly in concept (drag, scroll), while Repel and Magnify are cursor and hover first. On a phone there is no hover to rest on or move over, so those two would need an explicit tap-to-enlarge fallback, which was not observed. The close button is a clear tap target in open samples; Esc is desktop-only.

## Stealable mechanics for trade businesses (in ranked order, highest wow-per-effort first)

- **Magnify-style service index.** A short vertical list (drain clearing, water heater, leak repair) where the active line enlarges and shows a photo beside it. One list, big type, no carousel, very buildable with CSS transforms. Touch visitors need a tap-to-enlarge equivalent.
- **Repel-style rest-to-enlarge gallery.** Hovering or tapping a thumbnail lifts it large while neighbors politely move aside. Keep it to a small grid of 6 to 9 jobs so it stays fast.
- **Drag-with-momentum job strip.** A single draggable row or grid that glides and keeps going, instead of a paginated gallery or auto-playing carousel. Works with touch dragging and is honest about showing many jobs.
- **Bend-style scroll list, toned down.** A very subtle scale or tilt on scroll, with the list fully readable at rest. Never bend so strongly that prices or phone numbers distort.
- **The shelf metaphor, simplified.** Open-a-job-file cards that expand full-screen and close with a clear close button and Esc, with a one-line instruction at the bottom (tap a job to open it, close button to close it). The instruction line is the steal, not the bookshelf illustration.

## What NOT to copy

- Hover as the only way to reveal price, phone number, or booking info. Repel and Magnify fail that test on touch.
- A hidden close control. Always keep a visible close button, not Esc alone.
- A whole site built as one giant canvas room. A trade customer in an emergency needs the phone number in under 3 seconds, not a scene to explore.
- A shelf with no descriptions. Every tool on a trade tools page needs one plain line saying what it does and what the visitor gets.
- Demos as the only path to contact. Keep tap-to-call and the quote form one tap away from every demo.
- Experiments with no fallback. Every demo needs a static equivalent (a table, a phone number, a form) for visitors whose device, browser, or motion settings cannot run it.

## Caveat

- Not verified in this pass: phone-width layout, the shelf-to-list toggle switch, the bend distortion amount, the 7 untested samples beyond their names, and font names. No reduced-motion toggle was found in the accessible controls. Verified live: the shelf scene, all 11 sample names, the open and Esc and close flow, hash URLs, and the four sample behaviors described above (with the bend amount excepted).

## Sources

- FWA homepage listing: FWA of the Day, Oct 22 2026, 83 points, Interaction Library by Jungik Lee, launch link library.jjangik.kr
- Live browser review 2026-11-01 (9:45 to 10:23 AM EST session covering all three sites) and page-text review of https://library.jjangik.kr
