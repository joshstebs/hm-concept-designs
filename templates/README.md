# Operation Sweat Equity — $299 Website Templates

Niche-specific website templates for local businesses. Each template is personalized via URL parameters for outreach emails.

## Templates

### 1. [Auto Repair & Mechanic](./auto-repair/)

**Perfect for:** Auto repair shops, mechanics, collision centers, brake specialists

**Preview:** `auto-repair/index.html?biz=Geoff's Automotive&city=Windsor&phone=519-555-1234&address=123 Main St&niche=auto_repair`

**Features:**
- Service grid (repairs, oil changes, brakes, tires, AC, inspections)
- Hours of operation
- Example reviews (clearly labeled)
- Tap-to-call CTAs
- Contact form stub

---

### 2. [HVAC Services](./hvac/)

**Perfect for:** Heating & cooling, furnace repair, AC installation, HVAC contractors

**Preview:** `hvac/index.html?biz=AG Mechanical&city=Windsor&phone=519-555-1234&address=456 Oak Ave&niche=hvac`

**Features:**
- Service cards (AC, heating, maintenance, repairs, installations, duct cleaning)
- Emergency service callout
- Example reviews
- Quote request form
- Mobile-first design

---

### 3. [Cleaning & Janitorial](./cleaning/)

**Perfect for:** House cleaning, commercial cleaning, janitorial services, office cleaning

**Preview:** `cleaning/index.html?biz=Annie's Maid Service&city=Windsor&phone=519-555-1234&address=Serving Windsor&niche=cleaning`

**Features:**
- Residential & commercial services
- "Why Choose Us" trust section
- Example reviews
- Free quote form
- Recurring service options

---

### 4. [Auto Detailing](./auto-detailing/)

**Perfect for:** Auto detailing, car wash, mobile detailing, paint correction

**Preview:** `auto-detailing/index.html?biz=N&N Detailing&city=Windsor&phone=519-555-1234&address=789 Erie St&niche=auto_detailing`

**Features:**
- Three-tier package pricing (Express, Complete, Premium)
- Additional services grid
- Example reviews
- Booking form
- Package comparison

---

### 5. [Dental](./dental/)

**Perfect for:** Dentists, family dentistry, orthodontics

**Preview:** `dental/index.html?biz=Windsor Family Dental&city=Windsor&phone=519-555-1234&address=321 University Ave&niche=dental`

---

### 6. [Walk-In Clinic](./clinic/)

**Perfect for:** Walk-in medical clinics, family practice, urgent care

**Preview:** `clinic/index.html?biz=Family Care Walk-In&city=Windsor&phone=519-555-1234&address=555 Tecumseh Rd&niche=clinic`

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

- `biz` — Business name (e.g., "Geoff's Automotive")
- `city` — City name (e.g., "Windsor")
- `phone` — Phone number (e.g., "519-555-1234" or "(519) 555-1234")
- `address` — Street address (e.g., "123 Main St" or "Serving Windsor")
- `niche` — Niche identifier (e.g., "auto_repair", "hvac", "cleaning", "auto_detailing", "dental", "clinic")

### Example

```
auto-repair/index.html?biz=Geoff's Automotive&city=Windsor&phone=519-555-1234&address=123 Main St&niche=auto_repair
```

This updates:
- Page title: "Geoff's Automotive | Auto Repair in Windsor"
- Hero headline: "Your Trusted Auto Repair Shop in Windsor"
- All phone CTAs: "Call 519-555-1234" (tap-to-call)
- Address: "123 Main St, Windsor, ON"
- Footer: "© 2026 Geoff's Automotive"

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
│   └── index.html              # Dental template
├── clinic/
│   └── index.html              # Walk-in clinic template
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
| Auto Detailing | `auto-detailing/` | Package pricing, add-on services |
| Dental | `dental/` | Calm design, family-friendly, hours |
| Walk-In Clinic | `clinic/` | Walk-ins welcome, short wait times |

---

**For outreach workflow and email templates, see [`OUTREACH.md`](./OUTREACH.md)**
