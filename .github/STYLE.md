# sujaykher.de style guide

Keep every new page consistent with these rules. Source files live outside this repo (site-src): `site.css` plus the colour block in `build_site.py`. If this file and `site.css` disagree, `site.css` wins and this file gets updated. Sherpa should flag pages that break these rules.

## Voice
- First person, plain English, short sentences. Evidence over adjectives (no "passionate", "world-class", "elite", "seamless").
- Numbers only from the facts bank (kept outside this repo), never rounded up. No employer names in essays or decision records (About and the home timeline only). No client names, no internal figures.
- Each essay opens with the situation, then what I did, then what I learned.
- No "open to roles" or availability line anywhere on the site (Sujay, 8 Dec).
- Old URLs stay as redirect stubs (meta refresh plus canonical). Never delete them in a cleanup.

## Type
- Headings: Source Serif 4 (700 for h1, 600 for h2/h3). Body and UI: Inter 400, 600 for emphasis.
- Sizes: home h1 2.6rem (2rem mobile), page h1 2.2rem, h2 1.35rem, lede 1.12rem, body 1rem, small/meta 0.88rem, eyebrow labels 0.8rem uppercase with 0.08em tracking.
- Line length: content column max 760px.

## Colour (light / dark)
| Token | Light | Dark | Use |
|---|---|---|---|
| --text | #1d1f23 | #e9e7e3 | body text |
| --muted | #5b6170 | #a0a5b1 | meta, labels |
| --accent | #1f4e79 | #8db8e3 | links, icons, focus ring |
| --bg | #fbfaf8 | #14161a | page |
| --box | #ffffff | #1b1e23 | cards |
| --soft | #eef3f8 | #1d2733 | highlight panels |
| --line | #e4e1db | #2b2e35 | borders, dividers |

One accent colour only. No gradients, no shadows beyond a hairline border.

## Layout and spacing
- Spacing steps: 4, 8, 12, 16, 24, 40, 56 px. Section gap 40px.
- Cards: hairline border, 10px radius, 16px padding (radius is the one exception to the spacing steps).
- Mobile breakpoint 560px: buttons full width, grids to one column.

## Icons and images
- Line icons only (48x48 viewBox, 1.6 stroke, accent colour), nature themes (windmill, stars, river, mountain, forest).
- Portrait only on About and the share card. Images as WebP, with alt text.

## Accessibility
- Visible focus ring on every link and button. Contrast at least 4.5:1 for text.
- Every page: one h1, a meta description, and a canonical URL.
