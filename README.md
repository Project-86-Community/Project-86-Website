# Project 86 Website

The website for the Project 86 fan game. GitHub Pages serves the static files from the repository root, with no build step.

To work on it locally, run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000`.

## Updating for a new release

In `index.html`, change:

- the version in the hero button, the "What's new" section and the download section
- the download sizes, from the [itch.io page](https://project-86.itch.io/project-86)
- the patch notes link and the `og:description` meta tag
- the roadmap, from #news on Discord

## Assets

| File | Source |
| --- | --- |
| `hero.webp`, `hero-small.webp`, `share.jpg` | v2.3.0-alpha announcement, Discord #news, 13 December 2026 |
| `winter-camp.webp` | Release preview, Discord #news, 10 December 2026 |
| `million.webp` | 1,000,000 Legion milestone, Discord #news, 18 December 2026 |
| `ef-05.webp` | Anniversary announcement, Discord #news, 19 November 2026 |
| `ef-02.webp`, `reginleif-fido.webp` | itch.io page |
| `ef-04.webp` | v2.0.0-alpha.7 devlog on itch.io |
| `marks/` | Personal marks shipped with the game, each credited on the page to the author recorded in its game data |
| `p86-logo.png` | P-86 wordmark from the game |

Barlow is used under the SIL Open Font License, in `assets/OFL-Barlow.txt`.

The site is dark by default. The button in the footer switches to light, and the choice is remembered in the browser.
