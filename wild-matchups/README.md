# Wild Matchups marketing page

Buildless GitHub Pages landing page, intended for https://alvinyu.com/wild-matchups/.

- `index.html`: copy, screenshots, metadata, support/privacy links.
- `style.css`: responsive layout and self-hosted fonts.
- `assets/`: optimized artwork, actual app captures, icon, social preview, and font licenses.

Preview from the repository root with `python3 -m http.server 8766`, then visit
http://localhost:8766/wild-matchups/.

The app has not publicly launched. Both download placements deliberately display
“Coming soon on the App Store” as non-interactive labels. When the public App Store
URL is ready, replace each `<span class="button coming-soon">…</span>` with an anchor
to that exact URL and update the wording. Do not link to a search result or invent an ID.

No dependencies, analytics, cookies, external fonts, or third-party scripts.
Publish through the repository's existing GitHub Pages deployment.
