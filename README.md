# Personal portfolio

A Markdown-based portfolio published with GitHub Pages and Jekyll. The profile is in
`index.md`; the Render and OpenShift project pages are maintained separately in
`render.md` and `openshift.md`.

## Personalize the site

- Replace `Your Name` and the sample profile text in `index.md`.
- Update the project names, summaries, and live deployment URLs in `render.md` and
  `openshift.md`.
- Update the English, German, and English ATS CV links in `_layouts/default.html` and `index.md` if their public URLs change.
- Update the email address in `index.md`.
- Change `baseurl` in `_config.yml` if the repository name or Pages URL changes.

The shared page structure is in `_layouts/default.html`, and the visual styles are in
`styles.css`. Markdown pages use that layout through their front matter.

## Publish with GitHub Pages

This site uses GitHub Pages' built-in branch deployment and Jekyll; no GitHub Actions
workflow is required. Do not add a `.nojekyll` file, because that would disable Jekyll.

1. In the repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Select the `main` branch and the `/(root)` folder, then save.
4. Push your changes to `main`. GitHub will build the Markdown pages and show the
   published URL under **Settings → Pages**.

Because this is a project site, its URL is typically `https://zeljkosecan.github.io/personal-page/`.
