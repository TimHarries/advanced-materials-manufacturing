# Advanced Materials and Manufacturing — website

A static site (plain HTML/CSS, no build step) styled after the University of Exeter's research-centre pages, covering the five Advanced Materials and Manufacturing themes: Metamaterials, Nanomaterials, Additive Manufacturing, Critical Minerals, and Circular Economy.

## Files

```
index.html                   Overview / landing page
metamaterials.html
nanomaterials.html
additive-manufacturing.html
critical-minerals.html
circular-economy.html
assets/styles.css            Shared stylesheet
```

Content is drawn from the internal "Advanced Materials and Manufacturing Research Themes Framework" document, rewritten for a public audience — internal strategy notes (SWOT, gaps analysis, risk commentary) have been left out.

## Hosting on GitHub Pages (free)

1. Create a new repository on GitHub (e.g. `advanced-materials-manufacturing`).
2. Add these files to the repository root (keep the `assets/` folder structure).
3. Commit and push:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-org>/<repo-name>.git
   git push -u origin main
   ```
4. On GitHub: go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`.
6. Save. GitHub will publish the site at `https://<your-org>.github.io/<repo-name>/` within a minute or two.
7. Optional: add a `CNAME` file containing a custom domain (e.g. `materials.exeter.ac.uk`) if the university wants to point a real subdomain at it — this needs a DNS record added by IT Services.

## Using this as a starting point for T4

If this ultimately needs to live in the university's T4 (Terminalfour) CMS rather than GitHub Pages, the easiest path is:

- Copy the text content of each page (already public-facing, no internal jargon) into T4's standard content-type fields (page title, summary, body).
- The body copy is plain paragraphs and simple lists, so it should paste cleanly into T4's rich-text editor without needing the custom CSS.
- The stat call-outs and card grids are a nice-to-have layout; T4 templates usually have their own components for these (e.g. "feature panels"), so re-create them with the site's existing components rather than pasting raw HTML, unless T4 is configured to allow custom HTML blocks.

## Notes / things to double-check before publishing

- Colours and layout approximate Exeter's visual identity but are **not** pulled from the university's actual brand guidelines/logo files — swap in the real brand palette and logo before this goes live anywhere public.
- All external links point to real exeter.ac.uk pages that existed at the time of writing — check they still resolve.
- The Victrex commercial figures ($2.5M/$10M revenue predictions) and the "paused" status of the second Victrex partnership were pulled from an internal EPSRC visit deck — confirm with the Additive Manufacturing team that these are cleared for public disclosure before publishing.
