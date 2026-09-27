# Harbour & Main Website Templates

Professional, modern website templates built for real businesses. Clean code, mobile-first design, accessible, and ready to customize.

## Brand Identity

All templates use the Harbour & Main brand palette:

- **Navy:** `#0B1F3A` — primary color, trust, authority
- **Teal:** `#2A9D8F` — accent color, CTAs, active states
- **Cream:** `#F4F1DE` — surfaces, warmth, highlights

## Templates

### 1. [Local Service Business](./local-service/)

**Perfect for:** Plumbers, electricians, contractors, HVAC, landscaping, salons, repair services

**Features:**
- Mobile-first with sticky call button
- Trust indicators (years in business, customer count)
- Service grid layout
- Reviews section placeholder
- Tap-to-call throughout
- Contact form ready

**Best for:** Building trust and driving phone calls

[Preview](./local-service/index.html) | [Customize Guide](./local-service/README.md)

---

### 2. [Restaurant & Café](./restaurant/)

**Perfect for:** Restaurants, cafés, bistros, bakeries, catering, food trucks

**Features:**
- Elegant serif typography
- Menu highlights showcase
- Hours and location prominent
- Reservation CTAs
- Fixed header navigation
- Mobile-optimized

**Best for:** Showcasing atmosphere and enticing diners

[Preview](./restaurant/index.html) | [Customize Guide](./restaurant/README.md)

---

### 3. [Professional Services](./professional-services/)

**Perfect for:** Lawyers, accountants, consultants, financial advisors, therapists

**Features:**
- Calm, credible design
- Services with detail
- FAQ section (critical for professional services)
- Credentials display
- Multiple consultation CTAs
- Footer with office info

**Best for:** Building credibility and reducing client friction

[Preview](./professional-services/index.html) | [Customize Guide](./professional-services/README.md)

---

### 4. [SaaS Landing Page](./saas-landing/)

**Perfect for:** Web apps, software products, digital tools, subscription services

**Features:**
- Conversion-optimized layout
- Feature grid with benefits
- 3-tier pricing display
- Demo section with placeholder
- Social proof integration
- Multiple sign-up CTAs

**Best for:** Converting visitors to trial users or waitlist signups

[Preview](./saas-landing/index.html) | [Customize Guide](./saas-landing/README.md)

---

### 5. [Agency Portfolio](./agency-portfolio/)

**Perfect for:** Design studios, development agencies, creative teams, freelancers

**Features:**
- Studio/agency homepage
- Template gallery showcase
- Services overview
- Process explanation
- Work showcase grid
- Multiple contact CTAs

**Best for:** Showcasing work and attracting clients

[Preview](./agency-portfolio/index.html) | [Customize Guide](./agency-portfolio/README.md)

---

### 6. [Event Landing Page](./event-landing/)

**Perfect for:** Conferences, workshops, launches, meetups, webinars, seminars

**Features:**
- High-impact hero
- Live countdown timer
- Event details grid (when/where/cost)
- Schedule/agenda section
- Speaker showcase
- Embedded registration form

**Best for:** Driving event registrations with urgency

[Preview](./event-landing/index.html) | [Customize Guide](./event-landing/README.md)

---

## Quick Start

### Preview Locally

1. Clone or download this repository
2. Open any `index.html` file in a browser
3. No build step, no dependencies — just works

### Deploy a Template

**Option 1: Netlify (Recommended)**

1. Sign up at [netlify.com](https://netlify.com) (free)
2. Drag and drop your template folder
3. Custom domain in settings
4. Done — live in 30 seconds

**Option 2: Vercel**

1. Sign up at [vercel.com](https://vercel.com) (free)
2. Import your template folder
3. Auto-deploy on every change
4. Custom domain supported

**Option 3: Traditional Hosting**

1. Upload via FTP or file manager
2. Point to `index.html`
3. Works with any host (cPanel, etc.)

### Customize a Template

1. Read the template's README for detailed instructions
2. Update placeholders (business name, contact info, etc.)
3. Replace content sections with your info
4. Add real images/photos (optional)
5. Test on mobile and desktop
6. Deploy

## Design Principles

Every template follows these rules:

### 1. Mobile-First
- Responsive on all screen sizes
- Touch-friendly tap targets (44px minimum)
- Readable text without zooming
- Fast loading on slow connections

### 2. Accessible
- Semantic HTML5 (header, nav, section, footer)
- Proper heading hierarchy (h1 → h2 → h3)
- WCAG AA color contrast
- Keyboard navigation support
- Form labels and ARIA where needed

### 3. Performance
- No frameworks, minimal dependencies
- Inline CSS for instant render
- No external JS unless necessary
- Optimized for Core Web Vitals

### 4. Conversion-Focused
- Clear calls to action
- Multiple contact points
- Reduced friction to contact
- Trust signals throughout

### 5. Self-Contained
- Single HTML file per template
- Inline CSS (or linked to shared tokens)
- No build process required
- Works offline as static file

## Customization Best Practices

### DO

✓ Replace ALL placeholder text with real content
✓ Use your actual contact info (phone, email, address)
✓ Add authentic testimonials (with permission)
✓ Use your own photography or remove images
✓ Test on real mobile devices
✓ Check all links work
✓ Proofread carefully

### DON'T

✗ Use fake testimonials or reviews
✗ Invent statistics or customer counts
✗ Use stock photos of random people as "your team"
✗ Copy competitor content
✗ Leave placeholder text ("Your Business Name")
✗ Skip mobile testing
✗ Forget to update page title and meta description

## Brand Tokens

Shared design variables are in [`brand/tokens.css`](./brand/tokens.css). Import this file to use consistent:

- Colors (primary, accent, backgrounds)
- Typography scale (text sizes, font families)
- Spacing scale (margins, padding)
- Border radius (small, medium, large)
- Shadows (subtle to prominent)
- Transitions (fast, base, slow)

## Browser Support

All templates work in:

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile Safari (iOS 13+)
- Chrome Mobile (Android)

Graceful degradation for older browsers.

## File Structure

```
templates/
├── brand/
│   └── tokens.css              # Shared design variables
├── local-service/
│   ├── index.html
│   └── README.md
├── restaurant/
│   ├── index.html
│   └── README.md
├── professional-services/
│   ├── index.html
│   └── README.md
├── saas-landing/
│   ├── index.html
│   └── README.md
├── agency-portfolio/
│   ├── index.html
│   └── README.md
├── event-landing/
│   ├── index.html
│   └── README.md
└── README.md                   # This file
```

## FAQ

**Q: Can I use these templates for client projects?**

A: Yes, if you're a Harbour & Main client or have permission. Do not redistribute these as products.

**Q: Do I need to credit Harbour & Main?**

A: A small footer credit is appreciated but not required. Remove if you prefer.

**Q: Can I modify the design?**

A: Absolutely. Customize colors, fonts, layout — make it your own.

**Q: What if I need help customizing?**

A: Each template has a detailed README with instructions. Still stuck? Contact josh@harbourandmain.com

**Q: Can I use these with WordPress/Webflow/etc?**

A: Yes. Copy the HTML structure into your platform's custom code sections.

**Q: Are these SEO-friendly?**

A: Yes — semantic HTML, proper headings, meta tags. Update page titles and descriptions for best results.

**Q: How do I add a contact form that actually works?**

A: Use a form service like Formspree, Netlify Forms, or Google Forms. Replace the form `action` attribute with their endpoint.

**Q: Where should I host images?**

A: 
1. Same folder as HTML (for small sites)
2. Cloudinary/Imgix (for optimization)
3. Your server's images folder

Always optimize images before uploading (under 200KB each).

**Q: Can I combine elements from different templates?**

A: Yes! Copy sections between templates. Keep the shared `brand/tokens.css` linked for consistency.

## Adding Your Own Template

Contributing a new template? Follow this structure:

1. Create folder: `templates/your-template-name/`
2. Add `index.html` with inline CSS
3. Add `README.md` with customization guide
4. Use brand tokens from `brand/tokens.css`
5. Follow accessibility and mobile-first principles
6. Test on multiple devices
7. Update this main README with link

## License

These templates are provided for use by Harbour & Main clients and authorized users. Do not redistribute, resell, or package these templates as a product without permission.

## Support

Built by **Harbour & Main**

Questions, customization help, or need a custom design?

**Contact:** josh@harbourandmain.com

---

## Template Selection Guide

**Not sure which template to use?** Here's a quick guide:

| Your Business | Best Template | Why |
|---------------|---------------|-----|
| Plumber, electrician, HVAC | Local Service | Trust-focused, clear CTAs, mobile-first |
| Restaurant, café, bakery | Restaurant | Menu showcase, elegant, atmosphere |
| Lawyer, accountant, consultant | Professional Services | Credible, FAQ, consultation-focused |
| Web app, SaaS product | SaaS Landing | Conversion-optimized, pricing, features |
| Design studio, agency | Agency Portfolio | Work showcase, process, services |
| Conference, workshop, launch | Event Landing | Registration-focused, countdown, agenda |

**Still not sure?** The **Local Service** template is the most versatile and can be adapted for almost any small business.

## What's Next?

1. **Browse the templates** — click through to see which fits
2. **Read the specific README** — detailed customization guide
3. **Customize with your content** — replace placeholders
4. **Test thoroughly** — mobile, desktop, all browsers
5. **Deploy** — Netlify, Vercel, or your host
6. **Launch** — share your new site!

---

**Ready to get started?** Pick a template above and open its README for the full customization guide.
