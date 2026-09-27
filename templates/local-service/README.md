# Local Service Business Template

A professional, trust-focused template for local service businesses like plumbers, electricians, contractors, salons, and repair services.

## Features

- **Mobile-first responsive design** with sticky call button on mobile
- **Trust indicators** — years in business, customer count, availability
- **Service grid layout** showcasing your offerings
- **Reviews section** with placeholder for authentic testimonials
- **Tap-to-call** phone links throughout
- **Sticky navigation** that follows as users scroll
- **Accessible** semantic HTML with proper headings and focus states

## Brand Colors

- Navy: `#0B1F3A` (primary, headers, footer)
- Teal: `#2A9D8F` (accents, CTAs, icons)
- Cream: `#F4F1DE` (surfaces, highlights)

## Customization Guide

### 1. Business Information

Replace these placeholders in `index.html`:

- `Your Business` → your business name (appears in nav and title)
- `(555) 123-4567` → your real phone number (all instances)
- `info@yourbusiness.com` → your email
- `123 Main Street, Your City, ST 12345` → your address
- `[year]` → year established

### 2. Services Section

Update the four service cards:

```html
<div class="service-card">
  <div class="service-icon">⚡</div>
  <h3>Your Service Name</h3>
  <p>Description of what you offer.</p>
</div>
```

Change icons, titles, and descriptions to match your actual services. Add or remove cards as needed.

### 3. Trust Indicators

Replace placeholder stats with real numbers:

- Years in business
- Number of satisfied customers
- Availability (24/7, same-day, etc.)

If you don't have these stats, replace the section with your certifications, licenses, or service guarantees.

### 4. Reviews

**IMPORTANT:** Only include authentic customer reviews. Options:

1. Add real testimonials from your Google/Yelp/Facebook reviews
2. Remove the reviews section entirely until you have authentic testimonials
3. Link to your review profiles instead

### 5. Hero Section

Edit the headline and tagline to match your value proposition. Keep it clear and benefit-focused.

## Deployment

### Option 1: Static Hosting (Netlify, Vercel, GitHub Pages)

1. Create account at netlify.com or vercel.com
2. Drag and drop the `local-service` folder
3. Done — you'll get a live URL immediately

### Option 2: cPanel / Traditional Host

1. Upload `index.html` via FTP or file manager
2. Rename to match your domain path
3. Test all links work correctly

### Option 3: Local Preview

Just open `index.html` in any browser. Works offline.

## Accessibility Checklist

- ✓ All images have alt text (add when you use real images)
- ✓ Color contrast meets WCAG AA standards
- ✓ Keyboard navigation works throughout
- ✓ Phone and email are clickable links
- ✓ Semantic HTML (header, nav, section, footer)
- ✓ Mobile-friendly with touch targets

## Browser Support

Works in all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile Safari & Chrome

## File Structure

```
local-service/
├── index.html          # Main template file
├── README.md           # This file
└── ../brand/tokens.css # Shared brand variables
```

## Support

Built by Harbour & Main. Questions? Contact josh@harbourandmain.com

## License

Free to use for Harbour & Main clients. Do not redistribute as a product.
