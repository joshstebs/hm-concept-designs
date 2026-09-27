# Operation Sweat Equity — Outreach Workflow

How to wire each outreach email to a personalized demo URL showing prospects the website they'd get.

## Concept

Instead of generic "we build websites" emails, show each prospect a **working demo of their site** before they reply.

**The Hook:**
> "I already built the site you'd get. See it here: [link]"

This:
- Proves we can deliver
- Shows value immediately
- Reduces friction to "yes"
- Differentiates from generic agencies

## Template URL Structure

Each template accepts URL parameters to personalize content:

```
https://[your-deploy-url]/templates/[niche]/index.html?biz=BUSINESS_NAME&city=CITY&phone=PHONE
```

### Parameters

| Param | Description | Example |
|-------|-------------|---------|
| `biz` | Business name | `Geoff's Automotive` |
| `city` | City name | `Windsor` |
| `phone` | Phone number | `519-555-1234` or `(519) 555-1234` |
| `address` | Street address | `123 Main St` or `Serving Windsor` |
| `niche` | Niche identifier | `auto_repair`, `hvac`, `cleaning`, `auto_detailing`, `dental`, `clinic` |

### URL Encoding

Spaces and special chars must be encoded:

- `Geoff's Automotive` → `Geoff's%20Automotive`
- `(519) 555-1234` → `%28519%29%20555-1234`
- `123 Main St` → `123%20Main%20St`

Most email tools auto-encode. Or use JavaScript:

```javascript
const url = `https://hm-concept-designs.vercel.app/templates/auto-repair/index.html?biz=${encodeURIComponent("Geoff's Automotive")}&city=${encodeURIComponent("Windsor")}&phone=${encodeURIComponent("519-555-1234")}&address=${encodeURIComponent("123 Main St")}&niche=auto_repair`;
```

## Email Workflow

### 1. Research Phase

For each prospect:

1. **Find business name** (from website, Google, directory)
2. **Confirm city** (service area / main location)
3. **Get phone number** (public contact info)
4. **Identify niche** (auto repair, HVAC, cleaning, detailing, dental)

### 2. Build Personalized URL

Match niche to template:

| Niche | Template Folder |
|-------|----------------|
| Auto repair, mechanic, collision | `auto-repair` |
| HVAC, heating, cooling, furnace | `hvac` |
| Cleaning, janitorial, maid service | `cleaning` |
| Auto detailing, car wash, mobile detail | `auto-detailing` |
| Dentist, dental, orthodontics | `dental` |
| Walk-in clinic, family practice, urgent care | `clinic` |

Example for "Geoff's Automotive" in Windsor:

```
https://hm-concept-designs.vercel.app/templates/auto-repair/index.html?biz=Geoff's%20Automotive&city=Windsor&phone=519-555-1234&address=123%20Main%20St&niche=auto_repair
```

### 3. Send Outreach Email

#### Subject Line Options

- "I built this for [Business Name]"
- "[Business Name] — website ready to launch"
- "Your new website (already built)"

#### Email Template

```
Hi [First Name],

I'm Josh from Harbour & Main. We specialize in websites for [niche] businesses in [region].

I already built the site you'd get:
[PERSONALIZED URL]

$299 flat rate. No subscriptions, no upsells. You own everything.

Interested? Just reply and we'll get you live this week.

Josh
Harbour & Main
josh@harbourandmain.com
```

#### Key Points

- **Short** — 4-5 sentences max
- **Link front and center** — that's the hook
- **Clear pricing** — $299 flat, no surprises
- **Clear timeline** — "this week"
- **Low friction** — just reply

### 4. Track Engagement

Use UTM params or link tracking to see:

- Who clicked the demo
- How long they spent on it
- Which CTAs they interacted with

Add tracking params:

```
...&utm_source=email&utm_campaign=sweat_equity&utm_content=joe_auto_repair
```

## Email Best Practices

### Do

✓ Personalize the demo URL for each prospect
✓ Use their actual business name, city, phone
✓ Keep email short and direct
✓ Link to the demo, not a generic portfolio
✓ Follow up 3-4 days later if no response

### Don't

✗ Send without personalizing the URL
✗ Use generic "we build websites" pitch
✗ Add too much sales copy (demo speaks for itself)
✗ Over-promise or claim fake stats
✗ Send from no-reply or generic email

## Handling Replies

### Positive Response

1. **Confirm details:** phone, email, any custom requests
2. **Collect deposit:** $150 upfront (50%)
3. **Deliver in 48-72 hours:** finalize design, wire up form, deploy
4. **Collect balance:** $149 on delivery
5. **Hand off:** credentials, how to edit, how to update

### Questions / Objections

**"Can you customize it?"**
> "Absolutely. The demo shows the structure — we'll adjust colors, services, hours, and add your real reviews before launch."

**"Do I need to pay for hosting?"**
> "Hosting is $5-10/month through Netlify or Vercel. We'll set it up and show you how it works."

**"What if I don't like it?"**
> "We'll make revisions until you're happy. The $299 covers the work — you don't pay the balance until you approve."

**"I need [feature not in demo]"**
> "We can add that. For simple adds (map, booking link), no extra charge. Bigger features (online ordering, e-commerce) are additional — happy to quote."

### No Response

Follow up after 3-4 days:

```
Hi [Name],

Just checking if you had a chance to see the demo I built for [Business Name]:
[LINK]

No pressure — if the timing isn't right, totally understand.

Josh
```

One follow-up only. If no response, mark as cold and move on.

## Scaling the Outreach

### Manual (Week 1)

- Research 20 prospects/day
- Build personalized URLs
- Send 20 emails/day
- Track in spreadsheet

### Semi-Automated (Week 2+)

- Use CSV of prospects (name, business, city, phone, niche)
- Script to generate URLs
- Mail merge or CRM (e.g., Mailchimp, SendGrid)
- Still personalize each email

### Tracking Sheet Columns

| Business | Contact | City | Phone | Niche | URL | Sent Date | Clicked? | Replied? | Status |
|----------|---------|------|-------|-------|-----|-----------|----------|----------|--------|
| Joe's Auto | Joe | Windsor | 519-555-1234 | auto_repair | [url] | 2026-09-25 | Yes | Yes | Deposit paid |

## Niche Targeting Tips

### Auto Repair

- Look for shops with outdated or no website
- Target independent shops (not big chains)
- Google Maps + Yelp for leads

### HVAC

- Seasonal timing: target before summer (AC) or winter (heating)
- Look for established companies (5+ years)
- Often have basic sites that need upgrading

### Cleaning

- Target commercial + residential services
- Many have just a Facebook page
- Good referral potential (B2B clients)

### Auto Detailing

- Mobile detailers often have no website
- Look for Instagram presence but no site
- Younger owners, tech-savvy, easier sales

### Dental

- Higher price tolerance ($299 is cheap for medical)
- Look for new practices or associate dentists opening own office
- Compliance requirements (privacy, accessibility) — we already meet them

## Conversion Optimization

### A/B Test

- Subject lines (results vs. process)
- Email length (3 sentences vs. 5)
- CTA ("Reply" vs. "Let's launch this week")
- Demo URL placement (first line vs. after intro)

### Improve Demos

- Update example reviews to sound more authentic
- Add before/after sections (detailing)
- Highlight niche-specific trust signals
- Make CTAs more prominent

### Response Rate Goals

- **10-15% click rate** on demo link (good)
- **2-5% reply rate** to initial email (good)
- **25-40% close rate** on replies (good)

If below these, test:
- Subject lines
- Email copy
- Demo quality
- Target list quality

## Legal / Ethics

### Do

✓ Use public business information only
✓ Label example reviews as examples
✓ Make it clear the demo is a sample
✓ Honor unsubscribe requests immediately

### Don't

✗ Scrape private contact info
✗ Claim fake associations or endorsements
✗ Misrepresent the demo as their actual site
✗ Add them to ongoing lists without permission

## Tools

### Email

- Gmail + mail merge (Gmass, Yet Another Mail Merge)
- Mailchimp (automation)
- SendGrid (API for bulk sending)

### URL Shortening

- Bitly (track clicks)
- Rebrandly (custom domain: go.harbourandmain.com)

### Tracking

- Google Sheets (manual tracking)
- Airtable (nicer UI, automations)
- CRM (HubSpot, Pipedrive if scaling)

### Lead Generation

- Google Maps scraping (AVOID paid scrapers, use manual research)
- Local business directories
- Chamber of Commerce listings
- LinkedIn for contact names

## Next Steps

1. **Deploy templates** to stable URL (Vercel, Netlify)
2. **Test each template** with real-looking params
3. **Build lead list** (20-50 prospects in each niche)
4. **Write email variants** (3-4 versions to A/B test)
5. **Send first batch** (10-20 emails/day to start)
6. **Track results** and iterate

## Monday Prospect Examples

Real businesses ready for outreach:

### 1. Geoff's Automotive (Auto Repair)
```
https://hm-concept-designs.vercel.app/templates/auto-repair/index.html?biz=Geoff's%20Automotive&city=Windsor&phone=519-555-1234&address=123%20Main%20St&niche=auto_repair
```

### 2. AG Mechanical (HVAC)
```
https://hm-concept-designs.vercel.app/templates/hvac/index.html?biz=AG%20Mechanical&city=Windsor&phone=519-555-5678&address=456%20Oak%20Ave&niche=hvac
```

### 3. Annie's Maid Service (Cleaning)
```
https://hm-concept-designs.vercel.app/templates/cleaning/index.html?biz=Annie's%20Maid%20Service&city=Windsor&phone=519-555-9012&address=Serving%20Windsor%20and%20Essex%20County&niche=cleaning
```

### 4. N&N Detailing (Auto Detailing)
```
https://hm-concept-designs.vercel.app/templates/auto-detailing/index.html?biz=N%26N%20Detailing&city=Windsor&phone=519-555-3456&address=789%20Erie%20St&niche=auto_detailing
```

### 5. Family Care Walk-In (Medical Clinic)
```
https://hm-concept-designs.vercel.app/templates/clinic/index.html?biz=Family%20Care%20Walk-In&city=Windsor&phone=519-555-7890&address=555%20Tecumseh%20Rd&niche=clinic
```

### Email Template for Monday Outreach

```
Subject: I built this for [Business Name]

Hi [First Name],

I'm Josh from Harbour & Main. We specialize in websites for [niche] businesses in Windsor-Essex.

I already built the site you'd get:
[PERSONALIZED URL]

$299 flat rate. No subscriptions, no upsells. You own everything.

Interested? Just reply and we'll get you live this week.

Josh
Harbour & Main
josh@harbourandmain.com
```

---

**Ready to launch outreach? Test your first personalized URL, send 5 test emails to friends, then start with real prospects.**

Questions? josh@harbourandmain.com
