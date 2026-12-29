# Karasu Brazilian Jiu Jitsu Lab — website

Single-page static site for the gym in Córdoba, built with
[Astro](https://astro.build). Implements the chosen design direction
`design/karasu-bjj/02-poster-combate.html` («Cartel de combate»): ink black,
warm bone and the two reds sampled from the wall logo (`#cb2229`, `#9c1820`).

The build ships plain HTML and CSS with **no client-side JavaScript**. The only
raster asset is the entrance photo (`public/entrada.jpg`, ~95 KB); the logo,
belts and flying crows are traced/inline SVG.

## Commands

| Command           | What it does                                   |
| ----------------- | ---------------------------------------------- |
| `pnpm install`   | Installs Astro (the only dependency).        |
| `pnpm dev`       | Local dev server with hot reload.            |
| `pnpm build`     | Builds the static site into `dist/`.         |
| `pnpm preview`   | Serves the production build locally.         |

Requires pnpm 12.20.0 and Node 20 or newer.

## Editing content

Everything visible on the site lives in **`src/data/gym.ts`**:

- name, city, affiliation (Checkmat), `since` (2024)
- address, phone (`phoneDisplay` + `phoneHref`), Instagram handle and URL
- classes (Brazilian Jiu Jitsu / Con gi and Grappling / No-gi)
- opening days and time blocks (the table and the JSON-LD structured data are
  both generated from the same list)
- instructors: role, rank, belt colour (`black` | `brown`) and optional
  `record` list (palmarés)
- pricing note

Style tokens (colours, typography, spacing, motion) live in
`src/styles/global.css`. The design system is documented in
`design/system.md` (and `design/system.html`).

## Facts and sources

Public information was checked before publishing (no invented claims):

- Inauguration in the Polígono de Chinales (November 2024), Checkmat school,
  Joaquín Doctor graduated to black belt at the event — Revista El Remate
  (06/11/2024).
- Joaquín Doctor Cabello: European No-Gi IBJJF champion and Rome International
  Open gi champion in 2019 (Revista El Remate, 21/10/2019); European IBJJF
  2022 silver, Master 2 Light, purple belt (Cordópolis, 22/02/2022; BJJMetrics).
- Phone `656 63 84 39` and Instagram `@karasu_jiujitsu` are public directory
  data; Jaime's surname is not public, so the site only shows "Jaime".
- Entrance photo supplied by the gym; source PNG kept in
  `assets/entrada-original.png`, optimised copy in `public/entrada.jpg`.

## Project structure

```
src/
  data/gym.ts          # editable gym data (single source of truth)
  data/logo.ts         # traced SVG path of the crow logo
  styles/global.css    # design tokens, base styles, focus/selection, grain
  layouts/Base.astro   # <head>, meta tags, JSON-LD, skip link, SVG sprite
  pages/index.astro    # page composition
  components/
    Sprite.astro       # hidden SVG symbols: logo, belt, crow in flight
    Ticker.astro       # moving red strips (top / bottom)
    Header.astro       # sticky header with logo badge and phone
    Hero.astro         # KARASU + subtitle + LandingMark + shout + Oss stamp
    LandingMark.astro  # animated crow landing on the branch (static fallback)
    Band.astro         # diagonal red band (BJJ / No-gi Grappling)
    Marquee.astro      # big moving outline/red words
    Clases.astro       # Disciplinas slabs
    Horario.astro      # timetable table
    Equipo.astro       # instructors, belt icons, palmarés
    Entrada.astro      # entrance photo section
    Contacto.astro     # flock of crows, phone, address, tarifas, Instagram
    Footer.astro
    Logomark.astro
public/
  entrada.jpg          # entrance photo (1200×800, optimised)
  favicon.svg          # red sunburst disc with black crow
assets/
  logo-original.png    # original logo source (640×640)
  entrada-original.png # original entrance photo
design/
  karasu-bjj/          # chosen and alternative design artboards
  system.md, system.html  # design system documentation
```

## Credits

Site designed and built by Daniel Quero — <https://danielquero.es> (footer credits the name as a link).

## License

Proprietary — Copyright (c) 2026 Daniel Quero. All rights reserved. See
[`LICENSE`](./LICENSE) for the full notice; no permission is granted to copy,
modify, distribute, sublicense or use the project without prior written
authorization.

## Deploy

`pnpm build` outputs a fully static `dist/` folder (~150 KB total). Upload
it to any static host (Netlify, Cloudflare Pages, Vercel, GitHub Pages). No
server needed.

## Design notes

- Palette: ink `#0b0a09`, ink-soft `#151311`, bone `#f1ece2`, bone-dim
  `#a9a296`, accent `#cb2229` (logo disc red), accent-deep `#9c1820` (sunburst
  ray red). Bone text on accent is ~4.8:1; accent on ink is reserved for large
  display text (≥3.4:1).
- Typography: system sans only, heavy weights (800–900) for poster impact.
- The hero badge reproduces the wall logo: sunburst disc with both reds, black
  crow with bone outline and an outer bone ring. `LandingMark.astro` plays a
  2.5 s intro where the crow flies in and perches on the branch while the enso
  ring and a feather are drawn; with `prefers-reduced-motion` (or after the
  intro) it shows the static logo.
- Custom-drawn SVG belts (black with crimson tip, brown with ink tip) sit next
  to each instructor; the Contacto section has a hand-drawn flock using three
  crow poses (`crow-fly`, `crow-dive`, `crow-rise`).
- Copy includes the kids class note, BJJ sayings and «Oss» (hero stamp, contact
  sign-off and footer).
- No shadows: hierarchy comes from 2 px bone rules, flat colour blocks and a
  fixed print-grain overlay. `prefers-reduced-motion` stops tickers, marquees
  and the hero intro.
