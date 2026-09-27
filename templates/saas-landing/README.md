# SaaS / Product Landing Template

A conversion-focused template for software products, web apps, and digital services launching or seeking users.

## Features

- **Hero with dual CTAs** — trial signup and demo
- **Social proof section** for company logos (use only real clients)
- **Feature grid** highlighting product capabilities
- **Product demo section** with visual placeholder
- **3-tier pricing** with featured plan emphasis
- **Multiple conversion points** throughout page
- **Modern, trust-building design**

## Brand Colors

- Navy: `#0B1F3A` (primary, trust)
- Teal: `#2A9D8F` (CTAs, accents, active states)
- Cream: `#F4F1DE` (surfaces, alternating sections)

## Customization Guide

### 1. Product Name & Positioning

Replace throughout:

- `YourProduct` → your actual product name
- `[Solve Your Problem]` → specific problem you solve
- `[Product]` → your product name in copy

### 2. Value Proposition

The hero headline is CRITICAL. Make it:

- **Specific** — "Manage client projects" not "work better"
- **Benefit-focused** — what outcome does the user get?
- **Clear** — no jargon, no cleverness

Examples:
- "Ship better software, faster"
- "Turn website visitors into customers"
- "Manage freelance projects in one place"

### 3. Social Proof

**DO NOT FAKE THIS.**

Options:
1. Add logos of real customers/users (get permission)
2. Replace with user count: "Join 5,000+ teams"
3. Remove section entirely until you have real proof

Fake logos destroy trust permanently.

### 4. Features Section

Replace the six feature cards with YOUR actual features:

```html
<div class="feature-card">
  <div class="feature-icon">⚡</div>
  <h3>Your Feature Name</h3>
  <p>Specific benefit this feature provides.</p>
</div>
```

**Writing tips:**
- Lead with benefit, not feature name
- "Automatic backups" → "Never lose work again"
- Be specific: "Real-time collaboration" not "Work together"

### 5. Demo Section

Replace the placeholder with:

1. **Screenshot** of your product (actual UI)
2. **Video demo** (30-90 seconds, hosted on YouTube/Vimeo)
3. **Interactive prototype** link

No demo ready? Use:
- Wireframes with "Coming soon"
- Feature list instead
- Link to waitlist for early access

### 6. Pricing

**CRITICAL: Be honest about pricing.**

Update the three plans:

```html
<div class="pricing-card">
  <div class="plan-name">Starter</div>
  <div class="plan-price">$29</div>
  <div class="plan-period">per user/month</div>
  <ul class="plan-features">
    <li>Specific feature included</li>
    <!-- etc -->
  </ul>
</div>
```

**Pricing strategy tips:**
- **Don't use $XX** — either show real prices or remove section
- **"Contact us" pricing** only works for enterprise tier
- **Free tier?** Add it as first column
- **Annual discount?** Show both monthly/annual
- **No pricing yet?** Replace section with waitlist

### 7. CTAs (Calls to Action)

Update all CTA buttons:

- `Start Free Trial` → your actual CTA
- `hello@yourproduct.com` → your email
- `#waitlist` → your signup form URL

**CTA best practices:**
- Be specific: "Start free trial" > "Get started"
- Low friction: "No credit card required"
- Consistent: same CTA throughout page
- Visible: buttons should stand out

## Content Strategy

### Above the Fold (Hero)

Must communicate in 3 seconds:
1. What the product does
2. Who it's for
3. What action to take

### Features vs Benefits

❌ "Real-time collaboration"
✓ "Work together without email ping-pong"

❌ "Advanced analytics"
✓ "See which features users love (and which they ignore)"

### Social Proof Hierarchy

1. **Best:** Recognizable brand logos
2. **Good:** User count with context ("5K teams")
3. **Okay:** Industry recognition/awards
4. **Never:** Fake stats or made-up testimonials

## Pre-Launch vs Live Product

### Pre-Launch (No Users Yet)

- Remove social proof section
- Change hero CTA to "Join Waitlist" or "Request Early Access"
- Focus on the problem + vision
- Add "launching [month/quarter]" timeline
- Collect emails, don't promise features you don't have

### Early Product (Some Users)

- Real user count (even if small: "Join 47 teams")
- Real testimonials from beta users
- Clear pricing (even if discounted for early adopters)
- Highlight active development: "New features every week"

### Launched Product

- Full social proof
- Case studies or success stories
- Detailed feature explanations
- Clear onboarding path

## Conversion Optimization

### Multiple CTAs

Users should encounter CTA at:
1. Hero (immediately visible)
2. After features (convinced by capabilities)
3. After pricing (ready to buy)
4. Footer (last chance)

### Reducing Friction

Add near CTAs:
- "No credit card required"
- "Free 14-day trial"
- "Cancel anytime"
- "Setup in 5 minutes"

### Trust Signals

Add if you have them:
- Uptime guarantee ("99.9% uptime")
- Security badges (SOC 2, GDPR compliant)
- Money-back guarantee
- Customer support response time

## Technical Implementation

### Email Signup Form

Replace `mailto:` links with actual form:

```html
<form action="https://yourservice.com/subscribe" method="POST">
  <input type="email" name="email" placeholder="you@company.com" required>
  <button type="submit">Get Early Access</button>
</form>
```

Services that work:
- Mailchimp
- ConvertKit
- Buttondown
- Loops

### Analytics

Add before `</body>`:

```html
<script>
  // Google Analytics, Plausible, or your analytics tool
</script>
```

Track these events:
- CTA clicks
- Demo video plays
- Pricing card views
- Form submissions

## Accessibility

- ✓ Proper heading hierarchy
- ✓ Alt text on images (when you add them)
- ✓ Color contrast (WCAG AA)
- ✓ Keyboard navigation
- ✓ Focus states on interactive elements

## SEO

Update these:

```html
<title>YourProduct | Solve [Problem] for [Audience]</title>
<meta name="description" content="Specific benefit in under 160 chars">
```

Add Open Graph tags for social sharing:

```html
<meta property="og:title" content="YourProduct">
<meta property="og:description" content="Your description">
<meta property="og:image" content="https://yoursite.com/og-image.jpg">
```

## Deployment

1. **Quick:** Netlify/Vercel drag-and-drop
2. **Custom domain:** Add DNS records
3. **SSL:** Automatic on most hosts

## A/B Testing Ideas

Once live, test:
- Headline variations
- CTA button text
- Pricing display (monthly vs annual default)
- Hero image vs video
- Social proof placement

## Support

Built by Harbour & Main. Questions? josh@harbourandmain.com
