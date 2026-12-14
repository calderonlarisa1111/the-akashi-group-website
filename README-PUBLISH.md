# The Akashi Group Static Site

This repository is the publish-ready website for The Akashi Group.

Upload the contents of this folder as the public site root. There is no build step.

## Included Files

- `index.html` - the full one-page site
- `styles.css` - site styling
- `script.js` - animated hero canvas and mobile navigation
- `assets/` - logo, hero artwork, and favicons
- `robots.txt` and `sitemap.xml` - search engine files
- `CNAME` - custom domain file for hosts that use it
- `_headers` - security and cache headers for Cloudflare Pages and Netlify
- `vercel.json` - equivalent headers for Vercel
- `PROJECT-BRIEF.md` - brand and section notes

## Domain

Primary URL: `https://theakashigroup.com/`

The site metadata, sitemap, robots file, and `CNAME` are set for `theakashigroup.com`.

The live site is GitHub Pages, deployed by `.github/workflows/static.yml` on pushes to `main`. That workflow does not set the custom domain. Repository Pages settings do. `CNAME` records `theakashigroup.com` so the file matches the live domain.

## Contact

- Email: `info@theakashigroup.com`
- Phone: `(571) 456-0838`

Used in `index.html` (contact section, footer, and structured data).

## Recommended Path

Cloudflare Pages is the cleanest choice if the domain DNS is already managed in Cloudflare or if you are willing to move nameservers there. It will read `_headers`, issue HTTPS, and can automatically create the needed DNS record after the custom domain is attached.

Netlify is the fastest manual upload path. Drag this folder into a new Netlify site, assign `theakashigroup.com`, then update DNS to Netlify's target.

Vercel is also suitable for static hosting. Import or upload this folder as a static project with no build command; `vercel.json` carries the security and asset cache headers.

GitHub Pages is the live host. `.github/workflows/static.yml` deploys the repository root on pushes to `main`. The custom domain is set in Pages settings; `CNAME` matches that domain.

## DNS Notes

Add the custom domain inside the host dashboard before changing DNS.

For `theakashigroup.com`, create the apex record your host asks for:

- Cloudflare Pages: apex record -> your `*.pages.dev` project target
- Netlify: apex record -> your `*.netlify.app` site target
- Vercel: follow the Vercel dashboard's assigned DNS value
- GitHub Pages: apex records -> the targets shown in the repository Pages settings

`https://www.theakashigroup.com` redirects to `https://theakashigroup.com/`.

## Launch Check

After DNS and HTTPS are active:

1. Visit `https://theakashigroup.com/`.
2. Test desktop and mobile layouts, including the mobile menu.
3. Confirm the header logo, favicon, and hero image load.
4. Confirm the contact email and phone number work.
5. Check `https://theakashigroup.com/sitemap.xml`.
6. Submit the sitemap in Google Search Console when ready.
