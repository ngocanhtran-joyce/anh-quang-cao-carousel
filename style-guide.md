# Carousel style guide: construction products

This replaces the sample style guide (Zoe's) in carousel-starter.md. Claude follows it for every carousel.

## Size and files
- 1080 × 1350 PNG (Instagram 4:5), exported as `export/slide-1.png` … `slide-7.png`
- Source: `slides.html` (render with Playwright). Product cutouts: `cutouts/`

## Colors
- Background: dark asphalt `#15130f` → `#221e17` gradient, concrete grain + faint steel grid
- Orange `#f26a1b`: brand color, used for the one word that matters and tags
- Gold `#f5b300`: hazard stripes, numbers, spec chips, takeaway lines
- Light text `#fffaf2`, gray body `#b8b0a3`

## Type (all support Vietnamese)
- Headlines: Barlow Condensed 800, UPPERCASE, 104–140px, line-height 1.08 + bottom padding (so dots under ẹ/ọ aren't clipped). Don't use the 900 weight or negative letter-spacing.
- Body: Be Vietnam Pro 500, 27–34px, gray, key phrase bold white
- Labels/tags: Barlow Condensed 700, letter-spaced, orange or gold slanted tag

## Layout
- Gold/black hazard stripe at the top and bottom of every slide
- Top bar: tag on the left, slide number `01/07` on the right
- Product photos always cut out (background removed), with an orange glow behind and a floor shadow
- Benefit slides: numbered rows (gold number, orange left border) or a 2×2 card grid with hexagon icons
- One accent word per headline in orange, or in an orange skewed pill
- Cover: tag + 2-line question hook + products; "Lướt xem →"
- Last slide: products standing on a light card with "COMMENT “KEYWORD”"
- @handle centered at the bottom

## Writing rules
- Vietnamese, short, strong, no em dashes, no fake claims: only what the label says
- One idea per slide, 7 slides: cover, 5 content slides, CTA
