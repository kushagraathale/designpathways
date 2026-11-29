# Design Pathways

A static learning app for designers, design engineers, PMs, POs and QA.

- 32 chapters and 402 lessons, each with a 4-question check
- A 15-question test per chapter that sets a Bronze, Silver, Gold or Diamond badge, with a chime when you earn one
- 9 career paths, including Design Engineer, each ending in a certificate
- XP, levels, daily goals, streaks and 19 milestone achievements
- Tests save as you go, so you can resume after closing the page
- Progress is stored in the browser; Progress → Settings and backup lets you copy a backup code or download a file to restore elsewhere

## Files

- `index.html`: the app
- `assets/index.json`: chapter and lesson list, loaded first (about 170 KB)
- `assets/ch/<chapter>.json`: one chapter's lessons and quiz, loaded when opened
- `assets/index.js`, `assets/ch/<chapter>.js`: the same data for opening the site straight from disk
- `assets/marked.min.js`: Markdown renderer (marked 12.0.2, MIT)
- `og.png`: social sharing preview

## Hosting

Plain HTML, CSS and JavaScript with no build step. In **Settings → Pages**, deploy from the `main` branch, `/ (root)` folder.
