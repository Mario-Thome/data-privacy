# Data privacy

Public privacy policies for our apps. Each app lives in its own directory and
is published with GitHub Pages.

| App | German | English |
| --- | --- | --- |
| KickerZone | [kickerzone/](kickerzone/) | [kickerzone/en/](kickerzone/en/) |

Published pages:

- <https://mario-thome.github.io/data-privacy/kickerzone/> (German)
- <https://mario-thome.github.io/data-privacy/kickerzone/en/> (English)

The KickerZone app opens the page that matches its UI language. The pages use
the app's design tokens (light-grey page, white cards, slate hero with gloss,
pitch-green links) and follow the system light/dark preference; see
`assets/policy.css`.

## Publishing

`.github/workflows/pages.yml` deploys `main` to GitHub Pages. The repository
must have Pages configured once with **Source: GitHub Actions**. Every push to
`main` that changes HTML, CSS or SVG redeploys the site; `workflow_dispatch`
allows a manual run.

## Adding an app

1. Create a directory named after the app.
2. Add `index.html` (German) and `en/index.html` (English), linking the shared
   `assets/policy.css`.
3. Add the app to the table above and to the root `index.html`.
4. Open a pull request; the deploy runs from `main` after merge.
