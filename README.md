# Charandzins portfolio

This is a static website. Cloudflare Pages serves the files in `public/`; there is no build step.

## Deploy with Cloudflare Pages and GitHub

Push this repository to GitHub first, then:

1. Sign in to the Cloudflare dashboard and open **Workers & Pages**.
2. Select **Create application** → **Pages** → **Connect to Git**.
3. Authorize GitHub, choose this repository, and select the production branch (usually `main`).
4. Set the build configuration:
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `public`
   - Root directory: `/` (the repository root)
5. Select **Save and Deploy**. Cloudflare will build and publish the static files.
6. Open the deployment URL shown in Pages. The intended project name is `charandzins`, giving `https://charandzins.pages.dev` if that name is available.

If Cloudflare says the project name is already in use, choose an available name and replace `https://charandzins.pages.dev` with the actual Pages URL in `public/` metadata, `public/robots.txt`, and `public/sitemap.xml`, then redeploy.

### Optional: upload without Git

In **Workers & Pages** → **Create application** → **Pages** → **Upload assets**, upload the contents of `public/`. This creates a manual deployment; it will not automatically update from Git.

## Domain options

- Cloudflare Pages default: `<project-name>.pages.dev`, for example `charandzins.pages.dev`.
- Cloudflare Workers default (if deploying the separate Wrangler configuration): `<worker-name>.<account-subdomain>.workers.dev`, for example `charandzins.<your-account-subdomain>.workers.dev`.
- A custom domain such as `charandzins.com` or `charandzins.in` is a separate domain you must own/register. Add it under the Pages project’s **Custom domains** settings. Cloudflare does not automatically give you a free custom `.com` or `.in` domain.

This repository is configured for Pages as the primary deployment. The `wrangler.jsonc` file is for a separate Workers Static Assets deployment; its `workers.dev` address is not the Pages address.

## Forms

Both the contact and testimonial forms submit to the supplied Formspree endpoint, `https://formspree.io/f/xzerjdyv`. Confirm the Formspree form is active and that its recipient email is verified in Formspree.

## Testimonials

The two mock entries in `public/testimonials.js` are drafts (`published: false`) and are not displayed. The testimonial cards and homepage ticker stay hidden until at least three entries have `published: true`. Formspree collects submissions but does not publish them to the static site; review submissions, update the entries in `public/testimonials.js`, and let the next Pages deployment publish them. Once three or more are published, the cards and ticker appear automatically.

## SEO after deployment

Page titles, descriptions, canonical URLs, social-sharing metadata, structured data, `robots.txt`, and the sitemap are included. After the site is live:

1. Visit `/robots.txt` and `/sitemap.xml` on the deployed hostname and confirm their links use the same hostname.
2. Test the home page and key portfolio routes (for example `/work/social-media` and `/work/bombay-tribe`) directly, including a refresh on each route.
3. Check the deployed pages with Google’s Rich Results Test and PageSpeed Insights.
4. Add the site to Google Search Console and Bing Webmaster Tools, submit the sitemap, and request indexing. Rankings are not guaranteed by metadata alone.

The main search themes represented are freelance graphic designer in Hyderabad, brand identity, logo design, social media design, packaging, and UI/UX design. The existing DigiLeap, Bombay Tribe, and Indux Solar result claims are included as portfolio/experience content, not published testimonials.
