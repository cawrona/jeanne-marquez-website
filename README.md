# Jeanne Marquez — Violinist

Website for Filipino violinist Jeanne Marquez, hosted on GitHub Pages: https://cawrona.github.io/jeanne-marquez-website/

## How it works
- `index.html` holds the design. It loads all words, photos, videos and concerts from `content/site.json` when the page opens.
- `images/` holds the photos. Uploads from the editor land here.
- `.pages.yml` defines the editing forms in [Pages CMS](https://pagescms.org), where Jeanne edits the site.
- `EDITING.md` is a plain-language guide for Jeanne.

Fonts (Bodoni Moda, Jost) and libraries (GSAP + ScrollTrigger, Lenis, Swiper, lite-youtube-embed) load from Google Fonts and jsDelivr. There is no build step.

To preview locally, serve the folder (opening `index.html` directly can't load the JSON):

    python3 -m http.server 8000

## Setting up editing for Jeanne (one time)
1. Sign in at https://app.pagescms.org with the GitHub account that owns this repo, and install the Pages CMS GitHub App on this repo when asked.
2. Open the repo in Pages CMS, go to **Collaborators** and invite Jeanne by email. She does not need a GitHub account.
3. Send her `EDITING.md`.

## Before going live
- Fill in the booking email (Settings in the editor).
- Replace the portrait with a current high-resolution press photo.
- Get permission for the photos in `images/` (From the Top; Manila Symphony Orchestra; Manila Symphony Junior Orchestra), or swap in her own.
- Turn off the "draft preview" bar (Settings in the editor).

## Running costs (billed to Jeanne)
Hosting (GitHub Pages) and editing (Pages CMS free plan) cost nothing. The domain and any email cost money. To have Jeanne pay those:
1. In your Stripe account, create a Product such as "Website care — annual" with a yearly recurring price covering the domain, email and upkeep.
2. Create a **Payment Link** for it and send it to her. She enters her card once on Stripe's page and it renews automatically.
3. Turn on Stripe's **Customer portal** so she can update her card or download invoices.
