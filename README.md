# vaidyaka.com

The website of Vaidyaka, Amarnath Matthews's Ayurveda practice. It is separate from the ICA site.

Plain HTML and CSS with no build step, served by Cloudflare as static files (`wrangler.jsonc`).

- Each page is one `.html` file. Cloudflare serves `/about` from `about.html`.
- `styles.css` holds all styling.
- `_redirects` sends the old WordPress addresses to the new pages.
