# Hobart Cardio

A small, dependency-free link hub for useful pages and documents. The site is built with plain HTML and CSS and is hosted with GitHub Pages.

## Add or update links

Edit `index.html`. In the **Pages** or **Documents** section, replace the placeholder card with a link card like this, or copy it to add more:

```html
<a class="link-card" href="https://example.com" target="_blank" rel="noopener noreferrer">
  <span class="link-title">Link title</span>
  <span class="link-description">A short note about where this link goes.</span>
</a>
```

Keep the `rel="noopener noreferrer"` attribute when using `target="_blank"`. Commit the change to `main`; GitHub Actions will publish the updated site.

## Hosting

The workflow in `.github/workflows/pages.yml` deploys the site to GitHub Pages whenever changes are pushed to `main`. In the repository settings, make sure **Pages → Build and deployment → Source** is set to **GitHub Actions**. The first deployment may take a few minutes. The published address will be shown in the workflow run and under **Settings → Pages**.
