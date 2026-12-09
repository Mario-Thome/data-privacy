# Data privacy

Public privacy policies for our apps. Each app lives in its own self-contained
directory and is published with GitHub Pages.

| App | German | English |
| --- | --- | --- |
| KickerZone | [kickerzone/](kickerzone/) | [kickerzone/en/](kickerzone/en/) |

Published pages:

- Privacy policy: <https://mario-thome.github.io/data-privacy/kickerzone/> (German)
  and <https://mario-thome.github.io/data-privacy/kickerzone/en/> (English)
- User manual: <https://mario-thome.github.io/data-privacy/kickerzone/manual/>
  (German) and
  <https://mario-thome.github.io/data-privacy/kickerzone/manual/en/> (English)

The KickerZone app opens the page that matches its UI language. Its pages,
stylesheet and brand mark all live under `kickerzone/`, so policies for other
apps can be added without sharing or mixing app-specific files. The manual
lives under `kickerzone/manual/` and reuses the same stylesheet. The page uses
the app's design tokens (light-grey page, white cards, slate hero with gloss,
pitch-green links) and follows the system light/dark preference; see
`kickerzone/assets/policy.css`.

## Publishing

`.github/workflows/pages.yml` deploys `main` to GitHub Pages. The repository
must have Pages configured once with **Source: GitHub Actions**. Until it is
enabled, the deploy job stops at `actions/configure-pages@v5`; after enabling
it, re-run the workflow or push a change. Every push to `main` that changes
HTML, CSS or SVG redeploys the site; `workflow_dispatch` allows a manual run.

## Adding an app

1. Create a directory named after the app.
2. Keep everything that app needs inside it: `index.html` (German),
   `en/index.html` (English), an optional `manual/` tree with the same
   German/English split, and its own `assets/` directory (stylesheet, mark,
   images). Copy `kickerzone/assets/policy.css` as a starting point or adapt
   the app's own design tokens.
3. Add the app to the table above.
4. Open a pull request; the deploy runs from `main` after merge.
