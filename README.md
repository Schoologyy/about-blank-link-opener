# About Blank Link Opener

A lightweight, dependency-free page where you can enter a URL and open it in a new tab. The tab is created as `about:blank` and then navigates directly to the destination. URLs are restricted to `http` and `https`.

Opening the destination directly avoids iframe restrictions used by sites such as YouTube. The destination URL will appear in the new tab's address bar after it loads; a page cannot reliably keep `about:blank` in the address bar while showing sites that block iframe embedding.

## Deploy with GitHub Pages

The included GitHub Actions workflow deploys the site when changes are pushed to `main` and can also be run manually from the **Actions** tab. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if it is not already selected.

Once the first deployment finishes, the site will be available at:

<https://schoologyy.github.io/about-blank-link-opener/>
