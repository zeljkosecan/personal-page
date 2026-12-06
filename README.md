# Personal portfolio

A Markdown-based English/German portfolio published with GitHub Pages and Jekyll. English
pages are at the site root; their German translations are in `de/`. The profile is in
`index.md`; the Render and OpenShift project pages are maintained separately in
`render.md` and `openshift.md`.

## Personalize the site

- Replace the profile text in `index.md` and its German translation in `de/index.md`.
- Update the project names, summaries, and live deployment URLs in `render.md` and
  `openshift.md` and the corresponding translations in `de/`.
- Update the English and German CV URLs in `_config.yml` if their public links change.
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
