# Grail - Denormalized (Awwwards SOTD Nov 4, 2026)

- **Reviewed:** 2026-12-01 (live review in browser)
- **Live URL:** https://grail-app.com (note: grail.app does NOT load the site; it redirects to a GoDaddy parked page, "grail.app is for sale!", Buy Now $8,995. The real site is grail-app.com.)
- **Award:** Awwwards Site of the Day, Nov 4 2026 (score 7.35)
- **Why it matters:** A launch page for an iOS self-improvement app that turns real-world quests into RPG stats, built as one very long pinned scroll story in 8 numbered chapters. The page is a masterclass in *selling a feeling before a feature*: the problem ("everyone's out living, you're watching them do it on a screen") comes first, then a live 48-hour countdown, then a scroll-linked outcome list, then a working totem picker. Most stealable mechanic: the giant live countdown tied to one job and one call to action, plain JavaScript, no 3D needed. Most instructive failure: the page is full of controls that look interactive and do nothing, and its waitlist form has no visible submit button.

## Interaction model

Mostly scroll-driven theatre, with one genuinely working picker:

- **No real navigation.** Top bar holds only the Grail logo (a back-to-top button) and a "Join Waitlist" pill. No menu, no section links, no pricing, services, or contact link until the footer. The page is a linear story; the only way to jump is the waitlist anchor.
- **Hero is a moving diorama, not a picker.** A continuously auto-rotating 3D ring of white quest cards and guild shields sits under the huge headline "RECLAIM YOUR LIFE". Cards seen included "Leave your phone in another room for the next 2 hours" (Temperers of Steel), "Do something with your hands today that isn't typing" (Brotherhood of Tale), and "Sit in silence for 10 minutes. No podcast, no music, no phone" (Wind Shifters). Clicking a card did nothing; dragging did nothing; the ring kept rotating on its own.
- **48-hour countdown (Chapter 02), real and live.** A giant timer fills the background, observed ticking from 47:57:08 down to 47:47:49 over about 10 minutes of browsing, inside a morphing pink/lavender blob that wipes in. Copy: "Quest accepted. Clock's running." / "Forty-eight hours to go do the thing, because 'later' is how every one of [your plans dies]... Not 24, since a day is too easy to lose to work or weather or a bad mood."
- **Scroll-linked outcome list (Chapter 03).** "IT STARTS AS ONE QUEST. IT RARELY STAYS THAT WAY": a numbered list, 01-05 ("A chance to end up at someone's table" / "to be the only one out there" / "to find the place you'd have walked past" / "to find the scary thing was nothing" / "to come home with something to tell"), each with a real photo in the center. Rows fade and slide in and out as you scroll. No clicks; a scroll reveal.
- **Voice feedback (Chapter 04).** "WHAT WAS THAT LIKE? Leave a voice for yourself and for others." A black phone mockup with a microphone, a voice-note waveform, and pills Easy / Medium / Hard, plus voice cards with avatars, "0:18" and "+12". Clicking "Medium" did nothing, no selected state. Audio playback was not tested; no play action was clearly offered.
- **Totem picker (Chapter 05), real and the best interaction on the page.** "SIX TOTEMS. ONE'S YOURS." Tabs: Duck, Cat, Bear, Rat, Frog, Penguin. Clicking Cat changed the heading to "CAT / THE WITCHER", index (2), and copy to "Two swords, zero interest in your problems. Will save you, won't be nice about it." Clicking Penguin changed it to "PENGUIN / THE THIEF", index (6), "Looks like he's wearing a tux for a reason. Steals first, apologizes never", with a golden hooded penguin archer. The default Duck is "DUCK / THE KNIGHT", (1), "You should know better than to make a duck fight you." The 3D model swaps, but with a visible delay (the duck was still showing right after clicking Cat). Dragging the totem model did not rotate it; the drag selected page text instead. Selection is not saved across reload: after reloading, it reset to Duck.
- **Stats (Chapter 06).** "EVERY QUEST LANDS SOMEWHERE." Four bubble/dot columns rising from the bottom, labeled Charisma 24 (red-orange), Strength 52 (light blue), Wisdom 52 (pink), Intellect 24 (blue), with guild attribution per stat. Numbers were visible in screenshots but not in the page text layer. No click or hover interaction observed; a scroll-driven growing visualization.
- **Guild picker (Chapter 07), not a picker in practice.** "PICK YOUR GUILDS. THEY DEFINE YOUR QUESTS" / "Join a guild. Or start one." Floating shield emblems drift and rotate around the headline. Clicking the Keepers of Time shield did nothing, no selection, and no guild buttons exist in the page controls.
- **Waitlist form (Chapter 08).** "Get in early" / "Stop meaning to. Start doing." One required email textbox with a giant serif placeholder "YOUR EMAIL", an underline, and "Early access · No card, no spam." Clicking the field focused it and cleared the placeholder. There is NO visible inline submit button beside the field. The only "Join Waitlist" control is a floating pill (bottom-right at the top, bottom-center mid-page, disappearing at the footer); clicking it is an anchor jump to Chapter 08, not a submit, and at the bottom of the page it was reported "covered" and could not be clicked. No email was entered or submitted, so a successful signup was NOT verified. The Privacy page says the waitlist stores the email and a repeat-submission timestamp.
- **Footer:** "Made by Denormalized", grail@denormalized.co, Privacy / Terms / Support, "Real Life Happens Offline." The Privacy page at grail-app.com/privacy is real, plain black-on-white, "Last updated: 29 Nov 2026", and mentions a "stat quiz on the earlier version of the landing page", so the current page is a redesign and no quiz is on it now. Terms and Support were not clicked.

## Motion techniques

- **Preloader, confirmed on reload:** full-screen lavender/lilac, a small 3D book/card flipping with the dragon logo, "LOADING 100%" in serif, held at 100% briefly before the hero appears.
- **Scroll is the main interaction.** Very long pinned/scroll-jacked chapters: sections stay pinned while cards fly past (Chapter 01's black void, where a quest card is pinned center-screen while the headline scrolls away), backgrounds wipe in (the pink blob around the timer), white cards slide in tilted over the previous section (Chapters 03 and 07). Headlines split and slide, e.g. Chapter 04's "TELL FUTURE SELF / AND SEEKERS AFTER" and the totem headline overlapping the 3D model.
- **Continuous ambient motion:** the hero card ring rotates on its own; the countdown ticks every second; guild shields and totem models drift and rotate slowly; Chapter 03 rows and Chapter 06 bubble columns grow and fade with scroll position. Smooth fades and slides, no hard page loads (single page, plus /privacy and presumably /terms).

## Typography, color, navigation

- Type: two clear voices. Huge high-contrast serif display type (Didone/Times-like, very large, tight, often with letterspaced fragments like "RECLAIMYOUR LIFE" and "SIXTOTEMS. ONE'S YOURS.") for headlines, including giant outlined/background numerals "(2)", "(6)" for chapter numbers; and a small, clean grotesque sans for body copy, labels, and pills. Labels are small uppercase with wide tracking ("Chapter 01", "About Timer", "About Totems", "About Guilds"). Quest-card text is small sans on white cards. The waitlist placeholder "YOUR EMAIL" is set in the big serif, the form itself treated as a headline.
- Color: mostly black and white, with one loud accent system: lavender/lilac (preloader, hero background), hot pink (timer blob, selected totem tab, app icon), plus gold for the 3D totems, and small red-orange / light-blue / pink / blue coding for the four stats. Guild shields add red, yellow, blue, and pink. Overall: dark, premium, playful, black voids alternating with lilac/pink/white chapters.
- Nav: effectively none, logo plus "Join Waitlist" only, plus a floating "Join Waitlist" pill that follows you down the page, and a back-to-top control in the footer.

## Stealable mechanics for trade businesses (ranked by wow-per-effort)

1. **One job plus live countdown, giant numerals** (effort: LOW, plain JavaScript, no 3D). Steal Chapter 02 directly: "One job today. 48 hours to book it" with a huge ticking timer and a single call to action. Highest urgency-per-line-of-code on the page; a "book by Friday" or "same-week slot" timer is honest if tied to a real cutoff.
2. **Scroll-linked outcome list** (effort: LOW, IntersectionObserver or CSS scroll-driven animation). A numbered list, "What you get: no more cold showers / a quiet furnace / a car that starts first time", with a real photo in the middle that changes per row, rows fading in on scroll. Cheap, and it makes benefits feel like a story instead of a bullet list.
3. **Pick-your-option tabs that swap image plus copy** (effort: LOW, plain tabs, no 3D). "Pick your service / your package / your crew", 3 to 6 pills that swap a photo, a headline, and one line of copy instantly. The totem picker proves the pattern works with plain tabs; the gold 3D model is the expensive part and is not needed.
4. **Stats that pile up** (effort: LOW, count-up bars or counters). Jobs completed, years in business, 5-star reviews, response time, filling as you scroll. Same visual payoff as Grail's bubbles with a bar chart or counters, no WebGL.
5. **Floating quote pill plus one-field form** (effort: LOW). A persistent "Get a quote" pill that scrolls to a single-field form ("Your postcode / your phone number") with "No card, no spam"-style reassurance ("No obligation, reply within 1 working hour"). Grail's version is slightly broken, so copy the idea and add a real, visible submit button.

## What NOT to copy

- The 12,000+ px pinned scroll-jacked story. Impressive once and exhausting as a way to find a phone number, price, or service area. Trade customers want the answer in one screen.
- The gold 3D totems and rotating hero ring. Expensive to build and maintain, hides the actual offer, and on Grail the hero cards are not even clickable.
- No navigation and no service, pricing, or contact information until the footer. A trade site that copies this loses "do you cover my area / how much" visitors.
- The preloader. A "LOADING 100%" screen on a plumber's site is pure friction.
- Headline-as-form: setting "YOUR EMAIL" in giant serif looks great and is easy to miss as a field.
- A giant timer as decoration: if the deadline is not real, it is a dark pattern; if it is real, put the terms next to it.
- Fake interactivity: guild shields, Easy/Medium/Hard pills, and hero quest cards all look clickable and do nothing. On a trade site, a dead "Book now" destroys trust. Every control that looks clickable must do something.

## Caveat

Mobile/touch at phone width and prefers-reduced-motion support could NOT be verified (desktop browser, 1920px, mouse and keyboard only, no viewport-resize control). The design is heavily desktop-first in spirit: a 12k-px pinned scroll story, a rotating 3D card ring, a full-screen 3D totem that needs a large canvas, and tiny pill tabs. Treat "better on desktop" as a caveat, never a badge. The countdown, outcome list, tabs, and quote form must be built mobile-first, and the 3D and scroll-jacking left out. Keyboard: Home/End and the back-to-top button worked; the totem tabs are real tab controls. Unverified: audio/voice playback; Terms and Support links; Bear, Rat, and Frog totem descriptions (only Duck, Cat, Penguin were tested); waitlist success state; stats numbers (24/52/52/24) were seen visually, not in the page text.

## Sources

- Awwwards SOTD page: https://www.awwwards.com/sites/grail (Denormalized submission, SOTD Nov 4 2026, score 7.35)
- Live review 2026-12-01 of https://grail-app.com (grail.app is a GoDaddy parked page, verified live). Privacy page last updated 29 Nov 2026.
