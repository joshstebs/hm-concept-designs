# Restaurant / Café Template

An elegant, appetite-focused template for restaurants, cafés, bistros, and dining establishments.

## Features

- **Serif typography** for sophistication and warmth
- **Fixed header** that stays accessible while browsing
- **Menu highlights grid** showcasing signature dishes
- **Hours & location** prominently displayed
- **Mobile-optimized** with touch-friendly reservation CTAs
- **Elegant color palette** using Harbour & Main navy, teal, and cream

## Brand Colors

- Navy: `#0B1F3A` (primary, header, info cards)
- Teal: `#2A9D8F` (accents, CTAs, links)
- Cream: `#F4F1DE` (surfaces, highlights)

## Customization Guide

### 1. Restaurant Details

Update these in `index.html`:

- `Your Restaurant` → your restaurant name
- `(555) 123-4567` → your phone number
- `reservations@yourrestaurant.com` → your email
- `123 Main Street, Your City, ST 12345` → your address

### 2. Hero Section

Customize the headline and tagline to reflect your restaurant's personality:

```html
<h1>Welcome to Our Table</h1>
<p class="hero-tagline">Fresh ingredients, timeless recipes, warm hospitality</p>
```

### 3. About / Story Section

Replace placeholder text with your authentic restaurant story:
- Chef's background
- Culinary philosophy
- Inspiration for the restaurant
- Sourcing practices
- What makes you unique

### 4. Menu Highlights

Update the three featured dishes:

```html
<div class="menu-item">
  <div class="dish-image">🍝</div>
  <h3>Your Dish Name</h3>
  <p>Description highlighting ingredients and style.</p>
</div>
```

**Image Options:**
1. Replace emoji with actual food photography
2. Use CSS background gradients (already styled)
3. Link to professional food photos you own

### 5. Hours

Update the hours list with your actual operating hours:

```html
<ul class="hours-list">
  <li>Monday: Closed</li>
  <li>Tuesday–Thursday: 5pm–10pm</li>
  <!-- etc. -->
</ul>
```

### 6. Optional Additions

Consider adding:
- **Menu PDF link** — link to downloadable full menu
- **Dietary info** — vegetarian, vegan, gluten-free options
- **Special events** — wine nights, live music, seasonal menus
- **Online ordering** — if you offer takeout/delivery
- **Social media links** — Instagram for food photos

## Adding Real Food Photos

Replace the emoji placeholders:

```css
.dish-image {
  background: url('path/to/your-photo.jpg') center/cover;
}
```

Or inline in HTML:

```html
<div class="dish-image" style="background-image: url('your-photo.jpg');">
</div>
```

**Image Guidelines:**
- Use high-quality food photography
- Consistent lighting and styling
- Square or 16:9 aspect ratio works best
- Optimize for web (under 200KB per image)

## Deployment

Same as other templates:

1. **Netlify/Vercel:** Drag and drop folder
2. **cPanel:** Upload via FTP
3. **Local preview:** Open `index.html` in browser

## Accessibility

- ✓ Semantic HTML structure
- ✓ High contrast text
- ✓ Clickable phone/email links
- ✓ Keyboard navigation
- ✓ Screen reader friendly

When adding images, include descriptive alt text:

```html
<img src="dish.jpg" alt="Grilled salmon with seasonal vegetables and lemon butter">
```

## Mobile Considerations

- Fixed header collapses nav on small screens
- Hero section adjusts height for mobile
- Touch-friendly button sizes (minimum 44px)
- Tap-to-call phone links

## Typography

Uses system font stack for fast loading:
- **Headings:** Georgia serif (warm, classic)
- **Body:** System sans-serif (clean, readable)

To use custom fonts, add at top of `<style>`:

```css
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display&display=swap');

.hero h1, .menu-title {
  font-family: 'Playfair Display', serif;
}
```

## Support

Built by Harbour & Main. Questions? Contact josh@harbourandmain.com
