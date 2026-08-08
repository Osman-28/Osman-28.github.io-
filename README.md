# Osman — Portfolio Starter (Power BI / Fabric)

A static site, same mechanism as gabrieletoscano.github.io: plain HTML/CSS/JS,
hosted free on GitHub Pages, with each dashboard card linking to a Power BI
"Publish to web" embed URL that opens in an in-page modal.

## 1. Put it on GitHub Pages

```bash
# create a new repo on GitHub named exactly: Osman-28.github.io
# then, inside this folder:
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/Osman-28/Osman-28.github.io.git
git push -u origin main
```

GitHub auto-publishes it at `https://osman-28.github.io/` — no extra config,
no Actions needed for a plain static site like this one.

## Your existing repos worth pulling into this

Your GitHub (github.com/Osman-28) already has a few projects that fit
straight into the dashboards grid:

- **Ecommerce-Dashboard** — Power BI, online sales tracking. Republish it
  to web from a personal workspace and this becomes your first live card.
- **Tableau-Data-Visualization-Projects** — not Power BI, but worth its own
  "Other tools" section or filter tag if you want to show range.
- **LondonBikeRides** — Kaggle API + pandas + Tableau. Good "data
  engineering" story (API → pandas → viz) even outside Power BI.
- **Coffee-Sales-EXCEL-ANALYSIS** — more of a writeup than a live embed,
  could work as a case-study card that links to the repo instead of an
  iframe.

## 2. Get a Power BI embed link for each dashboard

**Only do this for reports built on public or synthetic data — see the
warning below.**

1. Open the report in Power BI Service (app.powerbi.com), in a workspace
   you own (not a shared/work workspace).
2. File → Export → **Publish to web (public)**.
3. Confirm the dialog (it *will* warn you the report becomes public to
   anyone with the link).
4. Copy the `https://app.powerbi.com/view?r=...` URL.
5. Paste it into that card's `data-embed="..."` attribute in
   `dashboards/index.html`.
6. Replace the placeholder thumbnail with a real screenshot in
   `assets/images/` and update the `<img>` tag.

## 3. Files

```
index.html              home page
dashboards/index.html   gallery + filters + embed modal
css/style.css           all styling (edit tokens at the top for colors/fonts)
js/main.js              scroll-reveal animation
```

Everything else (nav links, LinkedIn/GitHub URLs, email, copy) has
placeholder text marked `YOUR-...` — search and replace before publishing.

## ⚠️ Do not "Publish to web" your real NWC dashboards

"Publish to web" makes the report and its **underlying data** viewable by
anyone with the link, with no login and no access control — it can also be
indexed by search engines. That's fine for a portfolio piece built on Kaggle
data or a sample dataset. It is not fine for Procurement, Inventory or SRM
dashboards that sit on NWC's real supplier, spend, or inventory data — that
would expose confidential company data outside NWC, regardless of your
intent. Keep the portfolio dashboards built on public/synthetic data that
demonstrate the same techniques (DAX, star schema, Power Query) without the
confidentiality problem.
