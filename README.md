# Design Pathways

A static learning app for designers, design engineers, PMs, POs and QA.

- 32 chapters and 402 lessons, each with a 4-question check
- A 15-question test per chapter that sets a Bronze, Silver, Gold or Diamond badge
- 9 career paths, including Design Engineer, each ending in a certificate
- XP, levels, daily goals, streaks and 19 milestone achievements

Progress is saved in the visitor's browser (localStorage).

## Hosting

The site is plain HTML, CSS and JavaScript with no build step. `.github/workflows/pages.yml` deploys the repository root to GitHub Pages on every push to `main`.

If the first run fails because Pages is off, open **Settings → Pages**, set **Source** to **GitHub Actions**, then re-run the workflow.

## Files

- `index.html`: the app
- `assets/chapters.js`: lesson content
- `assets/quizzes.js`: topic checks and chapter tests
- `assets/marked.min.js`: Markdown renderer (marked 12.0.2, MIT)

## Run locally

Open `index.html` in a browser. No server is needed.
