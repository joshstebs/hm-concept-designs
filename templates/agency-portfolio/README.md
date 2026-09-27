# Harbour & Main Agency Portfolio

A studio/agency homepage showcasing the template gallery and services. This serves as both a portfolio piece and a functional index for the template collection.

## Purpose

This template demonstrates:

1. **Studio/agency homepage** structure
2. **Portfolio gallery** for showcasing work/templates
3. **Service offerings** presentation
4. **Process explanation** for client onboarding
5. **Brand consistency** across the Harbour & Main family

## Features

- **Hero with clear value prop** — what you do, for whom
- **Services overview** — three-column service breakdown
- **Template gallery** — cards linking to each template
- **Process section** — four-step workflow explanation
- **Multiple CTAs** — "Work With Us" throughout
- **Studio branding** — Harbour & Main visual identity

## Customization for Your Agency

### 1. Studio Name & Branding

Replace:

```html
<div class="studio-name">Harbour <span>&</span> Main</div>
```

With your agency name. The `<span>` styling makes the ampersand teal.

### 2. Value Proposition

Update hero headline:

```html
<h1>We Design Websites That <span class="highlight">Work</span></h1>
```

Make it specific to YOUR positioning:
- "We Build SaaS Products That Scale"
- "Beautiful Websites for Growing Businesses"
- "Digital Experiences That Convert"

### 3. Services

Update the three service boxes:

- Service 01: Design
- Service 02: Development
- Service 03: Templates (or Maintenance, Consulting, etc.)

Be specific about what each service includes and who it's for.

### 4. Template Gallery

Each template card links to an actual template. Update:

```html
<div class="template-card">
  <div class="template-preview">🔧</div>
  <div class="template-info">
    <h3>Template Name</h3>
    <p>Description of what it's for and key features.</p>
    <div class="template-tags">
      <span class="tag">Feature</span>
      <span class="tag">Benefit</span>
    </div>
    <a href="../template-folder/index.html" class="template-link">View Template →</a>
  </div>
</div>
```

**Preview Images:**
Replace emoji placeholders with:
1. Screenshots of actual templates
2. Custom illustrations
3. CSS gradients with icons (current approach)

To use screenshots:

```css
.template-preview {
  background: url('../template-name/screenshot.png') center/cover;
}
```

### 5. Process Steps

Customize the four-step process to match YOUR workflow:

```html
<div class="step">
  <div class="step-number">1</div>
  <h3>Your Step Name</h3>
  <p>What happens in this step.</p>
</div>
```

Examples:
- Discovery → Design → Build → Launch
- Consult → Prototype → Develop → Support
- Strategy → Creative → Development → Optimization

### 6. Contact Information

Update all contact links:

- `josh@harbourandmain.com` → your email
- Add phone number if you want calls
- Link to scheduling tool (Calendly, etc.)

## Using This as a Template Index

This page serves as a navigable gallery of all templates. When you add a new template:

1. Create template folder with `index.html`
2. Add a card to this gallery page
3. Link to the new template
4. Update root `README.md`

## Content Strategy

### For Your Studio

This page should answer:

1. **What you do** — clear, specific services
2. **Who you serve** — target customer/industry
3. **How you work** — process, timeline, expectations
4. **What you've built** — portfolio, case studies, or templates
5. **How to start** — clear CTA with next step

### Positioning Examples

**Template-focused:**
"We offer professionally designed website templates customized for your business. Faster than custom, better than DIY."

**Custom-focused:**
"We design and build custom websites for [industry]. Every project is unique, built from scratch for your brand."

**Hybrid:**
"Start with a proven template or go fully custom. We'll find the right fit for your budget and timeline."

## Optional Sections to Add

### Pricing

If you have standardized pricing, add:

```html
<section class="pricing">
  <h2>Transparent Pricing</h2>
  <div class="pricing-grid">
    <div class="plan">
      <h3>Template</h3>
      <p>$X,XXX</p>
      <p>Customized template, 2-week delivery</p>
    </div>
    <div class="plan">
      <h3>Custom</h3>
      <p>$X,XXX+</p>
      <p>Fully custom design, 4-6 week delivery</p>
    </div>
  </div>
</section>
```

### Case Studies

Replace or supplement templates with actual client work:

```html
<div class="template-card">
  <div class="template-preview">
    <img src="client-screenshot.jpg" alt="Client Name Website">
  </div>
  <div class="template-info">
    <h3>Client Name</h3>
    <p>Challenge, solution, results. Specific metrics if possible.</p>
    <a href="case-study.html">View Case Study →</a>
  </div>
</div>
```

### Testimonials

Add client quotes:

```html
<section class="testimonials">
  <blockquote>
    <p>"Working with [Studio] was seamless. Our new site gets compliments daily and conversion is up 40%."</p>
    <cite>— Client Name, Company</cite>
  </blockquote>
</section>
```

### Team

If you have a team:

```html
<section class="team">
  <h2>Meet the Team</h2>
  <div class="team-grid">
    <div class="team-member">
      <img src="headshot.jpg" alt="Name">
      <h3>Name</h3>
      <p>Role, specialty, or bio</p>
    </div>
  </div>
</section>
```

## SEO

Update meta tags:

```html
<title>Your Studio | Website Design & Development in [Location]</title>
<meta name="description" content="Custom website design and development for [industry/niche]. View our portfolio and get started today.">
```

Add structured data for local business if applicable:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ProfessionalService",
  "name": "Your Studio Name",
  "description": "Website design and development",
  "url": "https://yourstudio.com"
}
</script>
```

## Photography Tips

If you add real images:

**Studio photos:**
- Team photos (casual but professional)
- Office/workspace (shows you're real)
- Behind-the-scenes of design process

**Project screenshots:**
- Full desktop view + mobile view
- Consistent screenshot style
- Annotate key features if helpful

**Stock photo alternatives:**
- Use gradients + icons (current approach)
- Custom illustrations
- Abstract shapes/patterns
- No photos (minimal approach)

## Deployment

This page can serve as:

1. **Main studio homepage** — yourstudio.com
2. **Templates subdomain** — templates.yourstudio.com
3. **Portfolio section** — yourstudio.com/work

## Maintenance

Keep this page updated when:
- Adding new templates
- Changing services or pricing
- Client testimonials arrive
- Process evolves
- Team changes

## Support

Built by Harbour & Main. Questions? josh@harbourandmain.com
