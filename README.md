# Harbour & Main — Concept Designs

Concept website designs for Operation Sweet Equity: 48 Windsor/Essex County trades
businesses, one single-page concept site each, built **only** from information the business
publishes on its own website.

Each prospect gets an email with a link to their concept page. When they reply, Harbour & Main
builds the real thing.

## Structure

```
<slug>/index.html     one self-contained page per business (inline CSS, no build step)
<slug>/facts.json     every fact used on that page + its source URL, so any claim is checkable
_research/            provenance: the target list, search results, and the scraped text of each
                      business's own website that the pages were written from
```

`_research/pages/<slug>.md` is the source of truth for business content. If a claim is not in that file,
it does not belong on the page. Harbour & Main's concept disclosure and offer are separate from business claims.

## Hard rules for every page

1. **Only the business's own published information.** Name, trade, city, phone, email, address,
   company story, services, service-area list, FAQ text and any testimonials *they* publish.
2. **Nothing invented.** No testimonials, ratings, review counts, guarantees, warranties, prices,
   rates, hours, staff names, addresses, years in business, statistics, certifications, licences
   or awards that the business has not published itself. A section with no source is omitted, not
   filled in.
3. **Harbour & Main offer.** Every concept carries a separate section: `Like what you see? Just reply to Josh's email — we'll make it yours within a week. $299 flat, half up front.` This is Harbour & Main's offer, never the prospect's price.
4. **Concept banner** stays visible at the top of every page:
   `Concept website — designed by Harbour & Main for {Business}`
5. **Tap-to-call.** Every phone number is a `tel:` link, with a sticky call bar on mobile.
6. **Self contained.** One HTML file, inline CSS, no frameworks, no build step, no external JS.
   Photos (where used) sit on a CSS fallback so the design holds if the image fails.
7. **Structurally distinct.** Each concept uses a different layout device from the others — no
   recoloured template repeats.
8. **No emojis.** Premium and professional throughout.

## Thin-source businesses

A few targets have no working website of their own (only directory listings, or a site that no
longer resolves). Their pages stay deliberately restrained — business name, trade and known city
only — rather than inventing services. `facts.json` marks them with `"thin_source": true`:

- `larmik-plumbright`, `power-traxx`, `r-paterson`, `woodhams`, `extreme-car-cleaning`,
  and `crystal-clear` (no confidently-matching own site was found).

If a better source turns up for these, replace the page and re-run the checks.

## Identity hold

`temperate-control` currently resolves to a Toronto/GTA company under a different name, while this outreach list is for Windsor/Essex. Do not build or send that page until the local business's own website is confidently identified. An apparent match in search results is not sufficient.

## Deploying

Each folder is static, so a demo URL is just the folder served at a path. No build, no
dependencies, no environment variables.

## Provenance

`_research/businesses.json` is the target list as supplied. `_research/pages/*.md` carries the
`SOURCE:` URL for the scrape it came from. `facts.json` per business records the sourced business facts used in its page, plus its source URL. Verify rendered copy against that record before outreach. The Harbour & Main offer is identified separately.
