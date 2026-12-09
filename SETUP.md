# ERP-LEGA GitHub Pages starter

This package is intended for the root of `frenato/erp-lega`, on `main`. It uses the GitHub Pages built-in Jekyll build and requires no separate build workflow.

1. Extract the ZIP. Upload the **contents**, not the enclosing folder, to the root of the repository. Keep the existing README.md if desired. Ensure `_config.yml`, `index.html`, `_layouts`, `_includes`, `_data`, `_drafts` and `assets` are present. GitHub web upload may require adding folders separately if the browser does not support directory upload.
2. In repository Settings → Pages, select Deploy from a branch, `main`, `/(root)`, and Save. Remove any existing `.nojekyll` file if present. No such file was listed at the time of inspection.
3. Check Actions for the Pages build and deployment status. Visit https://frenato.github.io/erp-lega/ after the build succeeds.
4. Publish articles by copying `_drafts/article-template.md` to `_posts/YYYY-MM-DD-your-article-slug.md` and replacing placeholder text. All published posts appear together in the Articles section, newest first. No pillar or category field is needed; optional tags can describe functional topics. The four homepage pillar cards all link to the same Articles page. Do not publish the template unchanged. GitHub creates the `_posts` directory when you create a file with that path. The articles page and homepage update automatically.
5. Put screenshots or covers in `assets/images/articles/`. Refer to them using `{{ '/assets/images/articles/filename.png' | relative_url }}` in Markdown or the `image` front matter field for covers. Only use demo or anonymized data.
6. Change the look in `assets/css/style.css` and site settings in `_config.yml`. If switching to a custom domain later, set the domain in Pages settings and update `url` and `baseurl` (normally empty for a root-domain site).

The About page uses the previously approved copy. There are no fake published articles. The starter includes an RSS feed and sitemap via GitHub Pages-supported plugins. Google Fonts are loaded externally; system fonts are the fallback. No analytics, subscriptions, comments or search services are configured. The site source has not been deployed or run through a Jekyll build in this environment.
