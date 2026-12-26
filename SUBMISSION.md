# CSS Assignment Submission
Name: Shettima Abba
Assignment number: 3.6
GitHub repository URL: https://github.com/shetimaabba/module03_assignment3.6
Live preview URL: https://shettimaabba.github.io/module03_assignment3.6/
Direct social post URL: https://x.com/dev_fadawu/status/2136880974830928285

## What I built
I built the complete, responsive Amospikins Mentorship Program website,
recreating the reference design. It includes a sticky header with a CSS-only
mobile menu, a hero with stat cards and CTAs, a feature grid, a product showcase
with a featured item and a disabled button, pricing with a featured plan, a
testimonials section, a join/CTA form, a 3-column footer, and a back-to-top
button. Everything is driven by CSS custom properties and fluid responsive
layouts.

## What I learned (at least three points)
1. Planning the layout section by section and defining design tokens first made
   the whole build faster and more consistent.
2. Flexbox and Grid are complementary: Grid for the 2D section layouts,
   Flexbox for internal alignment (hero, nav, form rows, card internals).
3. Fluid values (`clamp()`, `auto-fit` + `minmax()`) dramatically reduce the
   number of media queries needed, but a couple of breakpoints are still needed
   for navigation and form stacking.
4. Testing at multiple widths and comparing to the reference side by side is the
   most reliable way to catch spacing and alignment gaps.
5. Accessibility basics (semantic landmarks, labels, aria-labels, reduced motion)
   should be baked in from the start, not added at the end.

## Biggest problem and how I fixed it
Matching the vertical rhythm between sections was hard because spacing felt
inconsistent across breakpoints. I fixed it by introducing spacing tokens
(`--space-xs` through `--space-xl`) and using `clamp()` on section margins and
paddings so the rhythm scaled smoothly. I verified the result against the
reference at desktop, tablet and mobile widths.

