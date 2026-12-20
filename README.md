# Profile Card

A responsive personal profile card built as a single `index.html` file with HTML, CSS and vanilla JavaScript. No frameworks or build step.

**Live demo:** https://vukung.github.io/profile-card/

## Features

- **Light/dark mode toggle** that follows the system theme on first visit, remembers the user's choice with localStorage, and applies it before render to avoid a flash of the wrong theme.
- **Live GitHub stats** fetched from the GitHub REST API, with a loading state and a fallback message if the request fails or is rate limited.
- **Responsive layout** tested at 360px, 768px and 1440px widths.
- **Accessible** semantic HTML, aria-labels, visible keyboard focus styles, and support for `prefers-reduced-motion`.
- **Small polish:** hover lift on the card and skill badges, animated theme icon, and a fade-in for the stats.

## Run locally

Clone the repo and open `index.html` in any modern browser. No install needed.

## How it was built

Built with OpenAI Codex across three iterations:

1. Generated the base card with the theme toggle and GitHub stats.
2. Reviewed and fixed issues: invalid HTML in the stats section, unguarded localStorage access, a theme flash on page load, live system theme changes, and the mobile browser bar color.
3. Polished the animations and spacing, and made sure every animation respects reduced-motion settings.
