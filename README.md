# About Blank Link Opener

A lightweight, dependency-free page where you can enter a URL and open it in a new tab. The tab is created as `about:blank` and then navigates directly to the destination. URLs are restricted to `http` and `https`.

Opening the destination directly avoids iframe restrictions used by sites such as YouTube. The destination URL will appear in the new tab's address bar after it loads; a page cannot reliably keep `about:blank` in the address bar while showing sites that block iframe embedding.

## Deploy with GitHub Pages

In the repository settings, open **Pages** and set **Build and deployment** to **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub Pages will publish future commits automatically.

The site is available at:

<https://schoologyy.github.io/about-blank-link-opener/>
