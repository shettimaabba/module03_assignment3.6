# CSS Assignment 3.6  Complete Website & Screenshot Recreation

## 1. What this project is
A complete, responsive single-page website for the Amospikins Mentorship Program,
recreating a visual layout from the provided design reference. It brings together
everything from assignments 3.1–3.5: selectors, box model, specificity,
typography, positioning, Flexbox, Grid, responsiveness and debugging.

## 2. Sections built
- Sticky header with CSS-only mobile hamburger menu
- Hero with headline, trust list, CTA buttons and stat cards
- "Why us" feature grid (3 cards)
- Product showcase (Laptop, Keyboard, Mouse)  featured + disabled button
- Pricing section (Starter, Pro, Team)  featured plan with badge
- Testimonials (3 quotes)
- Join / CTA card with a form
- Footer with 3 columns and copyright
- Fixed back-to-top button

## 3. Visual recreation process
1. Reviewed the reference design and noted layout, spacing, typography and colour.
2. Recreated the structure in HTML (semantic sections).
3. Built tokens in `:root` for colours, spacing, radii and fonts.
4. Styled section by section with Flexbox/Grid.
5. Compared the result to the reference at desktop, tablet and mobile widths.
6. Adjusted spacing, font sizes and alignment until they matched.

## 4. Design tokens
All colours, radii, spacing and font families are defined in `:root`. This made
it easy to keep the palette consistent and to tweak the theme in one place.

## 5. Responsiveness
- Fluid type with `clamp()`
- Fluid grids with `repeat(auto-fit, minmax(..., 1fr))`
- Hamburger nav below 768px
- Form stacks below 600px
- Small-screen padding adjustment below 360px

## 6. Accessibility
- Semantic landmarks: header, nav, main, section, footer
- Labels tied to inputs (`for`/`id`)
- `aria-label` on icon-only links/controls
- Sufficient colour contrast
- `prefers-reduced-motion` respected

## 7. Debugging & verification
- No horizontal scroll at 320px, 375px, 768px, 1024px, 1440px
- Tested with Chrome DevTools Device Toolbar and Firefox Responsive Mode
- Verified focus outlines, tab order and form label associations
- Checked the layout against the reference screenshot side by side

