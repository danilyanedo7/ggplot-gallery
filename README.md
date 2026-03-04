# ggplot gallery

A curated, reproducible collection of ggplot2 chart examples — including geospatial maps — built with [Quarto](https://quarto.org) and hosted on GitHub Pages.

## Repository layout

```
ggplot-gallery/
├── _quarto.yml                  ← site config, global code-fold settings
├── index.qmd                    ← home page
├── about.qmd
│
├── plots/
│   ├── distributions/
│   │   ├── index.qmd            ← auto-generated listing page
│   │   ├── violin-grouped.qmd   ← individual plot pages
│   │   └── …
│   ├── relationships/
│   ├── time-series/
│   ├── composition/
│   └── geospatial/
│       ├── index.qmd
│       ├── choropleth-sf.qmd
│       └── …
│
├── assets/
│   ├── scss/custom.scss         ← ALL custom styling is here
│   └── img/
│       └── thumbs/              ← 400×300 px thumbnail PNGs
│
└── .github/workflows/deploy.yml ← CI/CD
```


git init && git add . && git commit -m "initial"
git remote add origin https://github.com/danilyanedo7/ggplot-gallery.git
git push -u origin main
