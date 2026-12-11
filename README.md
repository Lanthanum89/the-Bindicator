# The Bindicator 🗑️

Never miss bin day again. A neighbourhood-shareable bin day checker — shows the next collection with colour-coded bin icons (food waste, recycling & garden, black bin), marks the council's confirmed Christmas/New Year date changes with an icy-blue snowflake style, and includes a full browsable calendar that runs indefinitely.

Installable as a PWA — works offline once added to your home screen.

## Structure

- `index.html` — the whole app: markup, styles, and logic in one self-contained file (no build step, no dependencies)
- `manifest.json` — Web App Manifest (name, theme colour, icons) for installability
- `sw.js` — service worker, cache-first for the static shell so it works fully offline once installed
- `icons/` — app icons (192px / 512px, plus maskable variants for Android adaptive icons), derived from the mascot artwork in `graphics/`
- `graphics/mascot-hero.png` — the full mascot illustration (with wordmark), used as the social share preview (`og:image`); the app icons are a cropped, full-bleed, text-free derivative of this same artwork
- `fonts/` — two self-hosted variable fonts (OFL-licensed, see `fonts/OFL-SpaceGrotesk.txt` and `fonts/OFL-NunitoSans.txt`): Space Grotesk for the title/logo (the one thing meant to stand out most) and Nunito Sans for everything else; self-hosted rather than CDN-loaded so it still works offline
- `characters/` — illustrated bin characters (food/recycling/black), each in two forms: a small flat `*-icon.png` used in the bin-tag pills and calendar chips, and a larger detailed `*-full.png` used for the header mascot

## Character

Beyond the raw schedule, the app has a bit of personality: an illustrated bin mascot in the header (click it, it wiggles), a vertical timeline of the next three collections, confetti on bin day, and dark mode support with a manual toggle (the sun/moon button in the header). The toggle defaults to your OS preference and remembers an explicit choice in `localStorage` after that.

Layout, top to bottom:

- A breadcrumb strip: today's date › West Berkshire › Schedule 1
- The hero card, with a thin progress bar across its top edge. It's empty the day after a collection and fills to the end of the next collection day (normally Friday → Thursday; over Christmas it stretches or shrinks to match the moved days). Below it, the next three collections as a timeline
- "Next recycling" / "Next black bin" boxes, because the black bin's three-week cycle is the one people lose track of
- A key, then the full calendar table behind a "Show all dates" button

The full calendar table only shows today and future dates, starting with six months and growing downwards three months at a time ("Load 3 more months"). A "Jump to date" picker generates whichever window is needed on demand, including years ahead. Food waste icons are muted in the table, since they appear every week and carry no information.

Food waste is collected every week, so it isn't useful as an accent colour — purple is reserved for the food-waste badge itself. The timeline's accent (top bar and dot) instead highlights whichever *extra* bin is due: green for recycling, black for the black bin, a green→black gradient when both are due, and a neutral grey on plain food-only weeks. The header mascot follows the same precedence, swapping between the three illustrated characters (food/recycling/black) to match.

## Running locally

Any static file server works, e.g.:

```
npx serve .
```

Service workers require HTTPS or `localhost`, so opening `index.html` directly via `file://` will skip PWA registration but the page itself still works.

## Deploying

Static hosting only — no backend. GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.

## Updating the schedule

The schedule isn't hardcoded — `index.html` generates it algorithmically from a repeating cycle (`generateSchedule()`, near the top of the `<script>`): collection is every Thursday, recycling & garden falls on odd weeks and the black bin every third week, relative to a confirmed anchor date (`CYCLE_ANCHOR`). This matches the council's published calendar and keeps running correctly forever — no yearly data entry needed for the regular cycle.

The one thing that does need a yearly touch-up is `XMAS_CHANGES`: the council moves some Christmas/New Year collections to other days and publishes the revised dates each December. It's a map of normal Thursday → revised date. The bins collected still follow the original Thursday's cycle; only the day moves. Moved collections show in icy blue with a ❄ and a "normally Thu …" note. Each December, add the new batch once the council publishes it (and drop past ones if you like).

## Known limitations

- Schedule is specific to West Berkshire Schedule 1 (Thursday) — check your own council's calendar before assuming this applies to you
- Christmas/New Year moves need entering by hand each December (see above)

## License

See [LICENSE](LICENSE).
