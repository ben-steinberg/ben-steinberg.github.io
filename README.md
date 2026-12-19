# Portfolio site

Plain HTML + CSS. No build step, no framework.

## Put it online (GitHub Pages)
1. Create a repo named `<your-github-username>.github.io`
2. Upload everything in this folder to it (drag and drop works on github.com, or `git push`)
3. Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save
4. After a minute it's live at `https://<your-github-username>.github.io`

## Add your stuff
- Renders/GIFs go in `assets/<project-name>/`
- In the HTML, replace each `<div class="placeholder">...</div>` with
  `<img src="../assets/<project-name>/hero.png" alt="what it shows">`
- Videos: `<video autoplay loop muted playsinline src="..."></video>`. Keep them under ~10 MB (GitHub's limit is 100 MB per file, but big files load slowly).
- Fusion interactive model: File → Share → Public Link → downloads OFF → copy the embed `<iframe>` into the commented `embed` block on the project page
- Resume: save it as `assets/resume.pdf`
- Search for `TODO` to find everything that still needs your own words

## Before publishing SSI work
Check with your SSI lead what you're allowed to show.
