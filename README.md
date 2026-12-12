# Sourav Debnath — Academic Portfolio

A fully static, frontend-only academic website. No backend, database, account, analytics, CDN or external runtime dependencies. Built with semantic HTML, CSS and vanilla JavaScript. Node.js 18+ is used only to generate static files. This replaces the suggested React stack intentionally to reduce complexity and improve portability; no existing source repository was supplied.

## Run
Open `dist/index.html` directly in your browser. Or from the project directory:

```bash
npm run build
npm run preview
```

Preview serves `http://localhost:4173` using Python 3, for local development only. No npm packages need installation.

## Edit
- `src/content.json`: biography, research, publications, experience, education, projects, skills and news.
- `src/components.mjs`: reusable HTML renderers.
- `src/styles.css`: white/navy design and mobile layout.
- `src/interactions.js`: navigation, filtering, active section and disclosure behavior.
- `public/images/profile.jpg`: portrait extracted from supplied CV.
- `src/content.json` → `cvUrl`: Google Drive CV sharing link, used by all three CV buttons. No local CV PDF is shipped. Ensure Drive sharing is set to Anyone with the link (Viewer), with downloads allowed.

Run `npm run build` after changes. To generate a sitemap and sitemap reference in robots.txt, set your actual deployment URL, including trailing slash:

```bash
SITE_URL=https://YOUR-DOMAIN.example/ npm run build
```

No canonical URL or sitemap is fabricated in the default build. Use the real URL when known.

## Deployment
- GitHub Pages: build and publish `dist/` using GitHub Pages' deploy workflow, or copy its contents to a Pages branch. Relative URLs support project subpaths.
- Netlify: build command `npm run build`, publish directory `dist`.
- Vercel: choose Other framework, build command `npm run build`, output directory `dist`.
- Any static hosting: upload the contents of `dist/`.

## Accuracy and privacy
Content follows `main_Sourav_Debnath_CV.pdf`. Published, accepted, submitted and dataset records are separated. Author lists are incomplete where the CV is incomplete; research overviews are not official abstracts. Unverified external paper PDFs, BibTeX, individual repositories, Google Scholar and ORCID are omitted. DOI and profile URLs come from the CV and have not been independently authenticated. The website links to the owner-supplied Google Drive CV. Check that this shared PDF is suitable for public viewing; its contents and permissions have not been verified. Confirm all publication statuses before deployment. The original CV was not modified. The review is in `REFERENCE-REVIEW.md` and test findings in `AUDIT.md`.
