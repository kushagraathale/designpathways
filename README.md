# Design Pathways

A static learning app for designers, design engineers, PMs, POs and QA.

- 32 chapters and 402 lessons, each split into Understand, Apply, Avoid and a 4-question check (3 right to finish; retries ask only what you missed)
- A 15-question test per chapter. 40% is the pass mark: 40% and up earns Silver, 65% Gold, 85% Diamond
- 9 career paths, including Design Engineer, each drawn as a walk through a garden and ending in a certificate. The next lesson follows the chosen path
- XP, levels, daily goals, streaks and 19 milestone achievements
- Tests save as you go, so you can resume after closing the page
- Progress is stored in the browser; You → Settings and backup lets you copy a backup code or download a file to restore elsewhere

## Files

- `index.html`: the app
- `assets/index.json`: chapter and lesson list, loaded first (about 170 KB)
- `assets/ch/<chapter>.json`: one chapter's lessons and quiz, loaded when opened
- `assets/index.js`, `assets/ch/<chapter>.js`: the same data for opening the site straight from disk
- `assets/marked.min.js`: Markdown renderer (marked 12.0.2, MIT)
- `assets/art/<chapter>.webp`: chapter pictures
- `assets/scenes/<path>-*.webp`: the path gardens, wide (`d`) and tall (`s`), with the walked path as a separate layer
- `assets/scenes.js`: where each chapter stop sits on its garden
- `assets/fonts/`: Figtree (SIL Open Font License, see `OFL.txt`)
- `og.png`: social sharing preview

## Hosting

Plain HTML, CSS and JavaScript with no build step. In **Settings → Pages**, deploy from the `main` branch, `/ (root)` folder.
