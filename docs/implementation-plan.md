# Simi Bachelorette Website Implementation Plan

## Target Direction

The reference direction is an editorial CDMX travel guide: terracotta plaster, dense tropical greenery, arched architecture, candlelit mezcal/taco imagery, cream editorial panels, forest-green content bands, thin gold linework, and large elegant serif typography. The site should feel like a bespoke weekend guide, not a generic event website.

## Current State

- The project is a static HTML/CSS/JS site with separate pages for `index.html`, `overview.html`, `itinerary.html`, `guide.html`, and `logistics.html`.
- The design foundation is already close: `css/tokens.css` defines terracotta, forest, cream, gold, Cormorant Garamond, Inter, and Allura.
- Shared styles exist in `css/globals.css` and `css/components.css`, but several pages duplicate navigation, icon, hero, and layout patterns.
- Many image paths are placeholders, and the `images/` folder is currently missing. This is the largest visual gap.
- Page CSS is split inconsistently between `css/pages/*.css` and root-level files like `css/itinerary.css`, `css/guide.css`, and `css/logistics.css`.

## Phase 1: Asset System

1. Create the `images/` directory structure:
   - `images/hero/`
   - `images/preview/`
   - `images/overview/`
   - `images/itinerary/`
   - `images/guide/`
   - `images/logistics/`
   - `images/decor/`

2. Produce or source the visual assets:
   - Full-bleed hero images for home, overview, guide, itinerary, and logistics.
   - Arched preview-card images for the home page.
   - Guide category images for eat, drink, do, and explore.
   - Itinerary day-card images.
   - Logistics card images for stay, transport, packing, and notes.

3. Optimize assets:
   - Use WebP where possible.
   - Desktop hero target: roughly 2400px wide, under 500KB.
   - Mobile hero target: roughly 900px wide, under 180KB.
   - Card images: under 150KB.
   - Add `width`, `height`, `loading`, and meaningful `alt` text on all images.

## Phase 2: Shared Design System Cleanup

1. Expand `css/tokens.css`:
   - Add darker terracotta overlay tokens for hero readability.
   - Add cream panel, muted border, and gold-line tokens.
   - Add reusable section spacing tokens.
   - Add stable z-index and transition aliases if needed.

2. Standardize typography:
   - Keep Cormorant Garamond for large editorial headings.
   - Keep Inter for small labels and body copy.
   - Keep Allura only for expressive handwritten Spanish accents.
   - Tune hero heading scale so it feels grand on desktop but does not overflow mobile.

3. Consolidate shared components in `css/components.css`:
   - One site nav pattern.
   - One mobile menu pattern.
   - One arched image mask.
   - One cream facts strip.
   - One button system.
   - One footer pattern.
   - One reusable decorative sun/line ornament style.

4. Remove page-level duplication gradually:
   - Normalize nav class names across all HTML pages.
   - Use `aria-current="page"` consistently.
   - Make `js/main.js` work against one set of nav selectors.

## Phase 3: Home Page

Goal: make `index.html` match the strongest reference page, especially Image 3.

1. Hero:
   - Use a full-viewport terracotta courtyard/arch hero image.
   - Place the headline left, large, stacked, and cream-colored.
   - Keep the CTA as a thin outline button.
   - Anchor the facts strip at the bottom over a dark translucent forest/terracotta overlay.
   - Add subtle grain and a warm gradient overlay for text contrast.

2. Preview section:
   - Use five arched image cards.
   - Match the reference rhythm: cream panel, staggered arch heights, small icon labels, editorial captions.
   - Ensure cards navigate to overview, itinerary, guide, and logistics.

3. Footer:
   - Use a compact forest-green footer with script accent and gold ornament.

## Phase 4: Overview Page

Goal: match Image 2.

1. Hero:
   - Use an image-led hero with the same CDMX arch/courtyard language.
   - Add a cream facts panel overlapping the hero and forest section.

2. Story section:
   - Build a two-column “For Our Girl” block with image on the left and text on the right.
   - Use forest background, cream text, and thin gold ornamentation.

3. People section:
   - Create a cream editorial panel with group energy copy and a row of arched/cropped images.
   - On mobile, convert the image row to a horizontal scroll or two-column grid.

4. Included section:
   - Build four cream cards on a forest background: stay, eat + drink, explore, celebrate.
   - Use real images and short specific copy.

## Phase 5: Itinerary Page

Goal: match Image 4.

1. Hero:
   - Use a terracotta courtyard/arch background with a large “Day by Day” headline.
   - Keep copy short and image-forward.

2. Day cards:
   - Build five wide cream cards stacked vertically.
   - Each card should include:
     - day rail
     - arched image
     - title and subtitle
     - description
     - three compact facts: where, vibes, includes
   - Ensure the cards remain readable on mobile by stacking content cleanly.

3. Closing CTA:
   - Add a forest-green closing band with gold text and an outline CTA.
   - Include a more complete footer on this page if the trip details need quick access.

## Phase 6: Guide Page

Goal: match Image 1.

1. Hero:
   - Use a moody hero background with the “CDMX Favorites” editorial headline.
   - Keep the script line: “Eat well. Drink better. Explore more.”

2. Category grid:
   - Four columns on desktop: Eat, Drink, Do, Explore.
   - Each column gets an arched image, three venue rows, and a thin outline CTA.
   - On mobile, use a clean accordion or stacked sections.

3. Dark feature band:
   - Add three content columns for saved spots, must-book experiences, and a vibe map.
   - Use small thumbnail rows, thin dividers, and gold line icons.

4. Local tip banner:
   - Add a horizontal image plus terracotta tip panel, matching the reference.

## Phase 7: Logistics Page

Goal: match Image 5.

1. Hero:
   - Use a strong image hero with “Logistics” and “The Details.”
   - Keep the copy practical and short.

2. At-a-glance strip:
   - Cream panel with dates, location, group size, vibes, and plans.
   - Thin dividers and line icons.

3. Logistics grid:
   - Forest background with four top cards and three lower cards.
   - Cards: Stay, Getting Around, What to Pack, and Important Notes.
   - Use consistent image sizes, no placeholder gradients.

4. Questions band:
   - Terracotta contact band with WhatsApp and Instagram.
   - Decorative leaves/flowers can be image assets or CSS background images.

## Phase 8: Motion and Polish

1. Add subtle scroll reveals through `data-reveal`.
2. Keep hover states restrained:
   - image scale inside arch
   - gold underline for nav
   - button color inversion
   - small upward card lift
3. Add `prefers-reduced-motion` fallbacks.
4. Add fixed texture overlays only where they improve warmth.
5. Avoid layout movement on image load by enforcing aspect ratios.

## Phase 9: Responsive Pass

Test at:

- 390px mobile
- 768px tablet
- 1024px laptop
- 1440px desktop

Responsive requirements:

- Hero text must never overlap nav or facts strips.
- Arched cards must keep stable aspect ratios.
- Facts strips must wrap into two columns on mobile.
- Itinerary cards must stack without cramped text.
- Guide category columns must become readable stacked sections.
- Footer links and contact blocks must not crowd.

## Phase 10: Verification

1. Run the site locally.
2. Open each page in a browser.
3. Verify:
   - no missing images
   - no horizontal scroll
   - active nav state works
   - mobile menu opens and closes
   - links navigate correctly
   - all images have alt text
   - all pages visually match the reference palette and composition

## Recommended Build Order

1. Create and optimize image assets.
2. Normalize shared tokens and components.
3. Fix shared nav and footer across all pages.
4. Rebuild home page hero and preview cards.
5. Rebuild overview.
6. Rebuild itinerary.
7. Rebuild guide.
8. Rebuild logistics.
9. Do responsive and accessibility pass.
10. Do browser verification and final polish.

## Definition of Done

- Every page uses the same polished visual system.
- There are no missing placeholder images.
- The site feels like the reference: terracotta, tropical, editorial, warm, and luxurious.
- Mobile layouts are intentional, not just squeezed desktop layouts.
- Navigation, CTAs, and links work across all pages.
- The final browser pass shows no broken layout, unreadable text, or obvious placeholder content.
