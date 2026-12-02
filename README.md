# Portfolio site

Plain HTML and CSS, no build step. Open `index.html` in a browser to preview.

## Files
- `index.html` — home: hero, design projects, in-progress work, music
- `about.html` — About Me
- `resume.html` — HTML résumé
- `projects/solar-oven.html` — case study; copy this file for each new project
- `css/style.css` — all styling
- `assets/` — photos and drawings

Anything highlighted yellow (class `todo`) still needs your info. Fill it in, then delete `class="todo"`.

## Adding a project each semester
1. Copy `projects/solar-oven.html` to `projects/new-name.html` and rewrite it.
2. Put its photos in `assets/`.
3. In `index.html`, copy the solar oven `<a class="proj">` block and point it at the new page.

## Publishing on GitHub Pages (free)
1. Make a GitHub account. Your username becomes the URL, so keep it professional.
2. Create a new **public** repository named exactly `USERNAME.github.io`.
3. On the empty repo page, click "uploading an existing file" and drag in everything inside this folder (not the folder itself). Commit.
4. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
5. After a minute or two the site is live at `https://USERNAME.github.io`. Submit that URL.

To update later, edit files on GitHub (pencil icon) or upload new versions.
