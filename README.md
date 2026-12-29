# About Blank Link Opener

A lightweight, dependency-free page where you can enter a URL and open it in a new `about:blank` tab. The destination loads in an iframe, so the new tab keeps its blank-page address. URLs are restricted to `http` and `https`.

## Deploy with GitHub Pages

The included GitHub Actions workflow deploys the site when changes are pushed to `main` and can also be run manually from the **Actions** tab. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if it is not already selected.

Once the first deployment finishes, the site will be available at:

<https://schoologyy.github.io/about-blank-link-opener/>

Some websites prevent iframe embedding. For those sites, open the link directly from the new tab.
