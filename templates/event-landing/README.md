# Event Landing Page Template

A high-impact one-page template for events, conferences, product launches, workshops, and campaigns. Designed for maximum conversion with clear CTAs throughout.

## Features

- **Fixed header** with persistent registration CTA
- **Hero with clear event info** — date, location, value prop
- **Live countdown timer** (JavaScript-powered)
- **Event details grid** — when, where, tickets
- **Agenda/schedule section** with numbered items
- **Speakers showcase** (optional, remove if not applicable)
- **Registration form** embedded on page
- **Multiple CTAs** driving to registration
- **Mobile-optimized** for on-the-go sign-ups

## Brand Colors

- Navy: `#0B1F3A` (primary, trust)
- Teal: `#2A9D8F` (CTAs, countdown, accents)
- Cream: `#F4F1DE` (surfaces, alternating sections)

## Customization Guide

### 1. Event Details

Replace throughout:

- `Your Event Name` → actual event name
- `March 15, 2026` → your date
- `Your City` → location
- `Venue Name, 123 Main Street` → actual venue
- Ticket pricing (Early Bird, General, etc.)

### 2. Hero Section

Update:

- Event date in readable format
- Location (city/venue)
- Tagline explaining value: "Join us for..." → what attendees get

### 3. Countdown Timer

The JavaScript countdown automatically calculates time remaining. Update this line:

```javascript
const eventDate = new Date('2026-03-15T09:00:00').getTime();
```

Change to YOUR event date and time. Uses 24-hour format.

**Alternative:** If you don't want a countdown, remove the entire `<section class="countdown">` and the `<script>` at bottom.

### 4. Event Details Grid

Update the three detail cards:

```html
<div class="detail-card">
  <div class="detail-icon">📅</div>
  <h3>When</h3>
  <p>Your date & time</p>
</div>
```

Include:
- **Date & time** (start/end if multi-day)
- **Venue address** (full address + map link optional)
- **Ticket info** (pricing, availability, deadlines)

### 5. Agenda / What to Expect

Replace the five agenda items with your actual schedule:

```html
<li class="expect-item">
  <div class="expect-number">1</div>
  <div class="expect-content">
    <h3>Session Name</h3>
    <p>Description and timing</p>
  </div>
</li>
```

Options:
- Hour-by-hour schedule
- Key sessions/topics
- Experience highlights
- Workshop descriptions

### 6. Speakers Section

**If you have speakers:**

Update speaker cards with:
- Real names
- Titles/companies
- Brief bios or expertise
- Real photos (replace placeholder)

**If no speakers:**

Remove entire `<section class="speakers">` block.

Alternatives:
- Sponsors/partners section
- Testimonials from past events
- Benefits/outcomes section
- FAQ

### 7. Registration Form

Update form action to YOUR form handler:

```html
<form class="register-form" action="https://yourservice.com/register" method="POST">
```

**Form handling options:**

1. **Email marketing tool**
   - Mailchimp, ConvertKit, ActiveCampaign
   - Copy their form action URL
   - Add hidden fields if required

2. **Eventbrite/Ticketing platform**
   - Replace entire form with their embed code
   - Or link to their registration page

3. **Google Forms**
   - Embed Google Form
   - Or link to external form

4. **Custom backend**
   - Point to your server endpoint
   - Handle POST data server-side

### 8. Pricing Strategy

**Free event:**
- Remove pricing from details
- Change CTA to "Register Free"
- Emphasize "Free admission" in hero

**Paid tiers:**
- Show all tiers clearly
- Highlight early bird discount
- Add deadline: "Early bird ends March 1"
- Consider urgency: "Only 50 spots left"

**Invite-only:**
- Change CTA to "Request Invitation"
- Remove pricing
- Add application/approval language

## Content Strategy

### Hero Headline

Make it clear and compelling:

❌ "Annual Conference 2026"
✓ "Design Leadership Summit 2026"

❌ "Join Us for an Event"
✓ "Learn From 20+ Industry Leaders"

### Tagline

Answer: "Why should I attend?"

- "Network with 500+ professionals"
- "Learn cutting-edge techniques you'll use Monday"
- "Shape the future of [industry]"

### Call to Action

Be specific and urgent:

- "Reserve Your Spot" (scarcity)
- "Get Early Bird Pricing" (savings)
- "Join the Waitlist" (exclusivity)
- "Register Free Today" (no-cost)

## Advanced Features

### Add a Schedule/Agenda Tab

If your event has a complex schedule:

```html
<section class="schedule">
  <h2>Full Schedule</h2>
  <div class="schedule-grid">
    <div class="time-slot">
      <div class="time">9:00 AM</div>
      <div class="session">
        <h4>Registration & Coffee</h4>
        <p>Main Lobby</p>
      </div>
    </div>
    <!-- repeat for each time slot -->
  </div>
</section>
```

### Add Sponsors Section

If you have sponsors:

```html
<section class="sponsors">
  <h2>Our Sponsors</h2>
  <div class="sponsor-logos">
    <img src="sponsor1.png" alt="Sponsor Name">
    <!-- only use REAL sponsor logos with permission -->
  </div>
</section>
```

### Add FAQ

Common questions reduce friction:

```html
<section class="faq">
  <h2>Frequently Asked Questions</h2>
  <div class="faq-item">
    <h3>What's included in the ticket price?</h3>
    <p>Your answer here.</p>
  </div>
</section>
```

Good FAQs for events:
- What's included in ticket?
- Refund/cancellation policy
- Dress code
- Parking/transit options
- Food provided?
- Accessibility accommodations
- Virtual attendance option?

### Add Social Proof

If this is a recurring event:

```html
<section class="social-proof">
  <p>"Last year's event was incredible. The connections I made changed my career."</p>
  <cite>— Past Attendee Name, Company</cite>
</section>
```

Or stats:
- "500+ attendees in 2025"
- "Rated 4.9/5 by past attendees"
- "98% would recommend to a colleague"

## Post-Event Usage

After the event, repurpose this page:

1. **Thank you page** for attendees
2. **Recap with photos** and highlights
3. **Recordings/resources** from sessions
4. **Announcement** for next year's event
5. **Waitlist** for next event

## Pre-Launch vs Launch vs Post-Event

### Pre-Launch (Announcing Soon)

- "Save the Date" CTA
- "Get Notified" email capture
- Remove detailed schedule
- Highlight date and general theme

### Early Bird Period

- Emphasize discount
- Add countdown to early bird deadline
- "Limited spots" urgency
- Full agenda revealed

### Near Event Date

- Sold out? Add waitlist
- Final call for registration
- Detailed schedule/logistics
- Attendee preparation (what to bring, etc.)

### Post-Event

- Replace registration with recap
- Add photos/videos
- Share key takeaways
- Announce next event date

## Form Best Practices

**Required fields:**
- Name (first + last or combined)
- Email (for confirmation)

**Optional fields:**
- Phone (if you'll call/text)
- Company (for networking)
- Dietary restrictions
- T-shirt size
- Session preferences

**Privacy:**
- Add checkbox: "I agree to receive event updates"
- Link to privacy policy
- Comply with GDPR/CCPA if applicable

## Technical Implementation

### Form Validation

Add HTML5 validation:

```html
<input type="email" required pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$">
```

### Analytics Tracking

Track these events:
- Hero CTA clicks
- Registration form views
- Form submissions
- Countdown timer views
- Speaker card clicks

### Confirmation Flow

After form submission:
1. Redirect to thank-you page
2. Send confirmation email immediately
3. Add calendar invite (.ics file)
4. Include event details and logistics

## Accessibility

- ✓ Alt text on speaker photos
- ✓ Proper heading hierarchy
- ✓ Form labels (even if visually hidden)
- ✓ Color contrast for text
- ✓ Keyboard navigation
- ✓ Descriptive link text

## SEO

Update meta tags:

```html
<title>Event Name 2026 | March 15 in Your City</title>
<meta name="description" content="Join us for [Event Name] on March 15, 2026. Register now.">
```

Add structured data:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Your Event Name",
  "startDate": "2026-03-15T09:00",
  "endDate": "2026-03-15T17:00",
  "location": {
    "@type": "Place",
    "name": "Venue Name",
    "address": "123 Main St, City, ST"
  },
  "offers": {
    "@type": "Offer",
    "price": "99",
    "priceCurrency": "USD"
  }
}
</script>
```

## Deployment

Host on:
1. **Netlify/Vercel** — instant deploy, custom domain
2. **Event subdomain** — event.yourcompany.com
3. **Eventbrite** — embed or link from their platform

## Support

Built by Harbour & Main. Questions? josh@harbourandmain.com
