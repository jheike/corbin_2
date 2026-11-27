corbin.de redesign concept - version 2 (teal and amber colour scheme, light animation)
=====================================================================================

Same pages and content as version 1. Changed: colour palette and a little motion.

Open index.html in a browser to view the German home page. English pages are in the en folder (en/index.html is the English home page); German subpages are in the de folder.

Colours
  Dark teal backgrounds, pale mint content areas, amber accent. The seat colour swatches in the configurator are unchanged product colours.

Animation (CSS and a few lines of JavaScript, no libraries)
  - Headline fades up on load.
  - Content blocks fade up as they scroll into view.
  - Buttons, brand chips and cards lift slightly on hover; the configurator swatches grow slightly.
  - Everything is switched off for visitors who set "reduce motion" in their system.

Structure
  index.html            German home page
  impressum.html        Imprint (data copied from the current site; needs review)
  datenschutz.html      Privacy policy PLACEHOLDER (must be rewritten and legally reviewed)
  de/                   German subpages
  en/                   English pages

Before going live
  1. Replace every [BRACKETED] placeholder (photos, prices, surcharges, shop terms).
  2. Rewrite datenschutz.html and have the legal pages reviewed.
  3. The four forms (quote and configurator, both languages) currently send to the TEST address jheike@comcast.net via mailto. Change it back to corbin@corbin.de, or connect a form service or server script to send without opening an email program.
  4. Fonts: Inter and Space Grotesk are named but not loaded (no third-party requests); system fonts are used unless you add self-hosted font files.
  5. Serve the site over HTTPS.
