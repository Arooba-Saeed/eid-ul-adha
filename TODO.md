# TODO - Luxury Vintage Eid Card (Index.html)

## Step 1: Update fonts to local files
- Add @font-face for CRAOS Serif + Magnite using files from `fonts/craos-serif-font/` and `fonts/magite-font/`.
- Remove Google Fonts links and Tailwind fontFamily references.
- Update all CSS `font-family` usage to match requested rules.

## Step 2: Update color palette
- Set page background to `#FFF9F2`.
- Set card glass to softer/lighter look using `#F6EBDD` + borders/glow with `#B68A52` and `#8B6914`.
- Replace all gold/champagne/midnight values in CSS.
- Update hardcoded inline styles that use old colors.

## Step 3: Keep layout + animations + JS unchanged
- Do not touch JS logic or IDs/classes used for animations.
- Only modify CSS visual styling (colors/transparencies/shadows) and font families.

## Step 4: Apply typography rules
- Headings / eid / Arabic label -> CRAOS Serif.
- Body/UI/buttons/badges/microtext -> Magnite.

## Step 5: Validate
- Open `index.html` in browser.
- Confirm fonts load locally (no Google Fonts).
- Confirm warm vintage aesthetic and lighter glass.

