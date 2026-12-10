# fernandomandrade.github.io

Personal page of Fernando Moura Andrade, Senior QA Engineer. Served by GitHub Pages from `main`.

Static HTML and CSS, no build step and no dependencies other than Google Fonts.

| File | What it is |
|---|---|
| `index.html` | The whole page: hero with career timeline, how I work, experience, toolkit, contact |
| `styles.css` | All styling. Tokens at the top follow the fmoura.dev brand board |
| `404.html` | Not-found page |
| `favicon.svg`, `icon-*.png`, `apple-touch-icon.png` | The `fm` monogram |
| `og.png` | 1200×630 link preview |

## Editing the career timeline

The bars in the hero sit on a time axis from Oct 2018 to Dec 2026. Each `<li>` takes
`--s` and `--e`, the start and end as a percentage of that span:
`(year + month/12 − 2018.75) / 8.25 × 100`. When the axis needs to grow, widen the span
and recompute the bars and the year ticks in `.axis`.

## Brand

Ink `#0C0F13`, Paper `#E8ECF1`, Fog `#98A2AE`, Line `#242A32`, Signal `#6AA6FF`
(links, the current role), Pass `#3FB950` (only for "done/passed").
IBM Plex Sans for text; JetBrains Mono only for dates.
