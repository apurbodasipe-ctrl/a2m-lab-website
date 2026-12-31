# A²M Lab Website

A responsive, static, SEO-ready starter website for the Advanced Additive Manufacturing Laboratory (A²M Lab), Dhaka University of Engineering and Technology (DUET), Bangladesh.

## Files
- `index.html` — all website content and SEO metadata
- `styles.css` — responsive design
- `script.js` — mobile navigation and current year
- `robots.txt` and `sitemap.xml` — crawler guidance and sitemap
- `assets/favicon.svg` — site icon

## Preview locally
Open `index.html` in a browser. For a local server, run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Deploy free on Vercel
1. Create a GitHub account and a new **public** repository named `a2m-lab-website`.
2. Upload all files and folders from this project to the repository root.
3. Create/sign in to a Vercel account using GitHub.
4. Select **Add New → Project**, import `a2m-lab-website`, and deploy. No build command is needed for this static HTML site; leave the output directory as the project root (or `.` if prompted).
5. In Vercel project settings, open **Domains**. Try `a2mlab.vercel.app`. If unavailable, choose another available subdomain such as `a2m-lab-duet.vercel.app`.
6. Once deployed, test the live URL on desktop and mobile.

## Google indexing
1. Open Google Search Console: https://search.google.com/search-console
2. Add the deployed website as a **URL-prefix property** using the exact `https://...vercel.app/` URL.
3. Verify ownership using one of the offered methods. For a static site, the HTML file or HTML meta-tag method can be used; add the provided file/tag exactly as Google instructs and redeploy.
4. In Search Console → Sitemaps, submit `https://YOUR-LIVE-DOMAIN/sitemap.xml`.
5. Use URL Inspection on the homepage and request indexing.
6. Replace the example domain in `index.html` (canonical, Open Graph and JSON-LD), `robots.txt` and `sitemap.xml` if the final Vercel subdomain differs.

## Important before publishing
The research themes on the page are introductory draft descriptions inferred from the lab name, not confirmed claims about active work. Review or replace them with the PI's approved research areas. Add only verified publications, equipment, contact details, staff/student profiles, photographs and news. The website currently contains no fabricated publication records or contact information.

The Vercel `a2mlab.vercel.app` name is a requested target, not a confirmed reservation. It must be checked in Vercel during deployment. Vercel's free Hobby plan is subject to its current eligibility and usage terms.
