# BhaktiVani-Shree

Traditional temple-inspired static website. The production custom domain is configured through Cloudflare Workers: **https://www.bhaktivanishree.com/**. This repository is the source for the site's HTML, CSS, images and crawler files.

## Source and deployment
- Keep the website files in the repository root and preserve the `assets/` directory structure.
- The production Worker must serve the repository's static files, including `index.html`, the HTML pages, `robots.txt`, `sitemap.xml` and `assets/`.
- After changes are pushed to `main`, deploy the updated static files to the Cloudflare Worker using the deployment workflow configured in the Cloudflare dashboard. Confirm the Worker is serving the latest commit before announcing changes.
- The custom domain and sitemap use the canonical HTTPS hostname `www.bhaktivanishree.com`.
- Test the home page, sitemap, robots file, all navigation links and images on mobile and desktop after deployment.

## Current content and rights status
- The public gallery displays only five photographs whose source and licence are identified in `image-credits.html`.
- Other supplied photographs remain in the repository but are not displayed until their ownership or reuse permission is confirmed.
- Hindi and Telugu music sections provide introductory context. No unreviewed lyric placeholders are published.
- Contact is currently through the BhaktiVani-Shree YouTube channel; no direct email or on-site form is published.
- The privacy policy describes the current static site and must be updated before adding analytics, advertising, forms or other tracking services.

## Before applying for AdSense
- Confirm the production Worker has deployed the latest repository version.
- Verify all scripture quotations, verse numbering and references against reliable editions.
- Add more substantial original Telugu, Hindi and English articles with useful explanations and trustworthy references.
- Expand temple histories and festival guides with original research and authoritative sources.
- Confirm image rights before publishing any additional supplied photographs.
- Add a public contact email if available.
- Review current AdSense publisher policies and privacy/consent requirements for the site's audience.
- Submit `https://www.bhaktivanishree.com/sitemap.xml` in Google Search Console and confirm pages are crawlable.

Google makes the final approval decision. This repository and checklist cannot guarantee AdSense approval.
