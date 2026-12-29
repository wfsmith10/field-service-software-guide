# field-service-software-guide

Static site published with GitHub Pages from the `main` branch root:
https://wfsmith10.github.io/field-service-software-guide/

- Edit pages in `content/*.html` (JSON metadata comment on the first line, then the body).
- Site config: `site.json`. Styles: `assets/style.css`.
- New page template: `templates/article-template.html`.
- Build and check links: `python3 build.py --check` (writes `index.html`, `<slug>/index.html`, `404.html`, `sitemap.xml`, `robots.txt` at the repo root). Commit the generated files.
- No dependencies, no analytics, no tracking.

## Published guides

- [Replacement Filter Finder](https://wfsmith10.github.io/replacement-filter-finder/)

- [Field Service Software Guide](https://wfsmith10.github.io/field-service-software-guide/)
  - [Jobber vs Housecall Pro: True Monthly Cost by Crew Size (2026)](https://wfsmith10.github.io/field-service-software-guide/jobber-vs-housecall-pro-true-cost/)
  - [Jobber Alternatives After a Price Increase: Cost by Crew Size](https://wfsmith10.github.io/field-service-software-guide/jobber-alternatives/)
  - [ServiceTitan Alternatives for Small Shops: Published Prices](https://wfsmith10.github.io/field-service-software-guide/servicetitan-alternatives-small-shops/)
  - [Electrician Software: Price Books, Quote Options & QuickBooks Sync](https://wfsmith10.github.io/field-service-software-guide/software-for-electricians/)
  - [Workiz vs Jobber vs Housecall Pro: Cost for 1 to 10 Techs](https://wfsmith10.github.io/field-service-software-guide/workiz-vs-jobber-vs-housecall-pro/)
