# Osman Khadri — Power BI / Fabric Portfolio

Personal portfolio site for Power BI and Microsoft Fabric work. Static site (HTML/CSS/JS, no framework, no build step), hosted on GitHub Pages, with each dashboard opening as a live, interactive Power BI report in an in-page viewer.

**Live:** https://osman-28.github.io

## Stack

- HTML / CSS / JS — no framework, no build step
- Power BI "Publish to web" for live report embeds
- GitHub Pages for hosting

## Structure

```
index.html              home page
dashboards/index.html   dashboard gallery — filters + embed viewer
css/style.css           styling and design tokens
js/main.js              scroll-reveal animation
```

## Adding a dashboard

1. Build the report in Power BI Desktop, publish it to a personal workspace in Power BI Service.
2. File → Export → Publish to web (public), copy the generated link.
3. Duplicate a card block in `dashboards/index.html`, set `data-embed` to that link and `data-tags` to a filter category.
4. Drop a preview screenshot into `assets/images/` and update the card's thumbnail.
5. Commit and push — no build step, live within a minute or two.

## Data policy

Every dashboard here runs on public or synthetic data. Power BI's "Publish to web" makes a report's underlying data openly viewable with no login, so nothing built on real employer or client data goes through this pipeline — portfolio pieces only.

## Roadmap

- [ ] Ecommerce sales dashboard
- [ ] Supply chain / vendor performance
- [ ] Retail sales performance
