# Operation Sweat Equity — $299 Website Templates

Niche-specific website templates for local businesses. Each template is personalized via URL parameters for outreach emails.

## Templates

### 1. [Auto Repair & Mechanic](./auto-repair/)

**Perfect for:** Auto repair shops, mechanics, collision centers, brake specialists

**Preview:** `auto-repair/index.html?biz=Joe's Auto Repair&city=Windsor&phone=519-555-1234`

**Features:**
- Service grid (repairs, oil changes, brakes, tires, AC, inspections)
- Hours of operation
- Example reviews (clearly labeled)
- Tap-to-call CTAs
- Contact form stub

---

### 2. [HVAC Services](./hvac/)

**Perfect for:** Heating & cooling, furnace repair, AC installation, HVAC contractors

**Preview:** `hvac/index.html?biz=Windsor HVAC&city=Windsor&phone=519-555-1234`

**Features:**
- Service cards (AC, heating, maintenance, repairs, installations, duct cleaning)
- Emergency service callout
- Example reviews
- Quote request form
- Mobile-first design

---

### 3. [Cleaning & Janitorial](./cleaning/)

**Perfect for:** House cleaning, commercial cleaning, janitorial services, office cleaning

**Preview:** `cleaning/index.html?biz=Sparkle Clean&city=Windsor&phone=519-555-1234`

**Features:**
- Residential & commercial services
- "Why Choose Us" trust section
- Example reviews
- Free quote form
- Recurring service options

---

### 4. [Auto Detailing](./auto-detailing/)

**Perfect for:** Auto detailing, car wash, mobile detailing, paint correction

**Preview:** `auto-detailing/index.html?biz=Premium Detail&city=Windsor&phone=519-555-1234`

**Features:**
- Three-tier package pricing (Express, Complete, Premium)
- Additional services grid
- Example reviews
- Booking form
- Package comparison

---

### 5. [Dental & Medical](./dental/)

**Perfect for:** Dentists, family dentistry, medical clinics, healthcare practices

**Preview:** `dental/index.html?biz=Windsor Dental&city=Windsor&phone=519-555-1234`

**Features:**
- Calm, trust-focused design
- Service categories (general, cosmetic, restorative, emergency, pediatric, orthodontics)
- "Why Choose Us" section
- Office hours
- Example patient reviews
- Appointment request form

---

## How URL Personalization Works

Each template reads URL parameters and updates the page content dynamically:

### Parameters

- `biz` — Business name (e.g., "Joe's Auto Repair")
- `city` — City name (e.g., "Windsor")
- `phone` — Phone number (e.g., "519-555-1234" or "(519) 555-1234")
- `niche` — Optional niche identifier (not currently used in display, reserved for tracking)

### Example

```
auto-repair/index.html?biz=Joe's Auto Repair&city=Windsor&phone=519-555-1234
```

This updates:
- Page title: "Joe's Auto Repair | Auto Repair in Windsor"
- Hero headline: "Your Trusted Auto Repair Shop in Windsor"
- All phone CTAs: "Call 519-555-1234"
- Footer: "© 2026 Joe's Auto Repair"

### JavaScript Implementation

Each template includes a script that:

1. Reads URL params on page load
2. Updates all personalized elements
3. Converts phone to `tel:` links
4. Falls back to placeholders if params missing

## Brand Identity

All templates use Harbour & Main brand colors:

- **Navy:** `#0B1F3A` (primary, headers, trust)
- **Teal:** `#2A9D8F` (CTAs, accents, active states)
- **Cream:** `#F4F1DE` (surfaces, alternating sections)

## Quality Standards

Every template includes:

✓ **Sticky mobile nav** with call CTA
✓ **Hero** with business name + city
✓ **Services grid** (4-6 services)
✓ **Hours placeholder** (where applicable)
✓ **Example reviews** clearly labeled as examples
✓ **Tap-to-call primary CTA**
✓ **Contact form stub** (ready for integration)
✓ **Subtle H&M footer credit**
✓ **Mobile-first responsive design**
✓ **Self-contained** (works offline, no build step)

## Content Guidelines

### What's Included

- Generic service descriptions applicable to the niche
- Placeholder hours
- Example reviews labeled as "Example reviews for demonstration purposes"
- Generic trust indicators ("Reliable," "Professional," etc.)

### What's NOT Included

- No fake statistics or unverified claims
- No invented customer counts
- No fake certifications or awards
- No pricing (except honest placeholders like "$XX" in detailing packages)

## File Structure

```
templates/
├── brand/
│   └── tokens.css              # Shared design system
├── auto-repair/
│   └── index.html              # Auto repair template
├── hvac/
│   └── index.html              # HVAC services template
├── cleaning/
│   └── index.html              # Cleaning services template
├── auto-detailing/
│   └── index.html              # Auto detailing template
├── dental/
│   └── index.html              # Dental/medical template
├── README.md                   # This file
└── OUTREACH.md                 # Outreach email guide
```

## Testing Templates

### Local Testing

Open any template with params:

```
file:///path/to/templates/auto-repair/index.html?biz=Test Shop&city=TestCity&phone=555-1234
```

### Preview Without Params

Templates work without params — placeholders like "Your Auto Repair" and "(555) 123-4567" appear.

### Mobile Testing

Use browser dev tools or test on real device. All templates are mobile-first with sticky call CTAs.

## Deployment

### For Outreach

Templates are hosted at:

```
https://hm-concept-designs.vercel.app/templates/[niche]/index.html?params
```

Or similar deployment URL.

### For Production

After client signs up:

1. Clone template
2. Replace URL params with hardcoded content
3. Add real contact form endpoint
4. Add real reviews (with permission)
5. Update hours
6. Deploy to client's domain

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile Safari & Chrome (primary target)

## Technical Notes

- No external dependencies
- Inline CSS for instant render
- Vanilla JavaScript for params
- Works offline as static files
- Accessible (semantic HTML, WCAG AA contrast)

## Support

Built by **Harbour & Main** for Operation Sweat Equity.

Questions? Contact josh@harbourandmain.com

---

## Quick Reference

| Niche | Template Path | Key Features |
|-------|--------------|--------------|
| Auto Repair | `auto-repair/` | Services grid, hours, reviews |
| HVAC | `hvac/` | Emergency callout, installation focus |
| Cleaning | `cleaning/` | Residential + commercial, trust section |
| Auto Detailing | `auto-detailing/` | Package pricing, before/after focus |
| Dental | `dental/` | Calm design, family-friendly, hours |

---

**For outreach workflow and email templates, see [`OUTREACH.md`](./OUTREACH.md)**
