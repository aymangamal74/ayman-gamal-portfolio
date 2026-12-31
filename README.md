# Ayman Gamal — Portfolio

Personal portfolio site for **Ayman Gamal**, Data Analyst based in Riyadh, Saudi Arabia. It presents selected analytics, data modeling, business intelligence and research projects, along with experience, toolkit and contact details.

**Live site:** https://aymangamal74.github.io/ayman-gamal-portfolio/

![Portfolio preview](og-image.png)

---

## Highlights

- **Modern, responsive one-page design** — custom layout that works on desktop, tablet and mobile, with reduced-motion support.
- **Selected work** — six project cards, each linking to its GitHub repository; the first card is the *Data Professional Survey Breakdown* dashboard, with a **Live report** link to Microsoft Fabric.
- **Data modeling showcase** — features the *Shipments Data Modeling* Power BI project (23-sheet Excel workbook → documented star schema).
- **Live Fabric report** — the *Data Professional Survey Breakdown* card opens the interactive dashboard published in Microsoft Fabric.
- **Linked credential** — the DataCamp Data Analyst Career Track fact in the About section links to the [certificate](https://www.datacamp.com/completed/statement-of-accomplishment/track/bc4e654c100ba288bd2d524f544de3f71689c537).
- **SEO & social sharing** — Open Graph and Twitter card metadata plus a custom 1200×630 social preview image (`og-image.png`).
- **Structured data** — `schema.org` `Person` JSON-LD for search engines.
- **Accessibility** — skip-to-content link, focus styles, semantic landmarks and descriptive `aria-label`/`alt` text.
- **No build step** — plain HTML, CSS and JavaScript, deployed automatically to GitHub Pages.

---

## Page Sections

| Section | What it shows |
|---|---|
| Hero | Introduction, portrait, key skills strip and an illustrative analytics card |
| 01 / Selected Work | Six projects: Data Professional Survey Breakdown (live in Fabric), Home Finder, Shipments Data Modeling, Personal Finance Database, Movie Correlation, AI & ML Companies in Egypt |
| 02 / Experience | Data Analyst and Data Analyst Intern roles plus IT administration during military service |
| 03 / Toolkit | Programming, Data Analysis, Visualization, Data Modeling, Data Preparation, Workflow |
| About | Short bio and quick facts (education, GPA, DataCamp Data Analyst Career Track linked to its certificate, languages) |
| 04 / Contact | Email, phone, WhatsApp, LinkedIn, GitHub and a downloadable portfolio QR code |

---

## Featured Projects

| # | Project | Focus | Links |
|---:|---|---|---|
| 01 | Data Professional Survey Breakdown | Business intelligence · Power BI, Microsoft Fabric, DAX | [Live report](https://app.fabric.microsoft.com/links/GjOjpqMXIp?ctid=19fe7ed7-01ca-4ae6-9cb4-3d75b5264420&pbi_source=linkShare) · [Power-BI](https://github.com/aymangamal74/Power-BI) |
| 02 | Home Finder — House Price Analysis | Machine learning · Python, Pandas, scikit-learn, Seaborn | [Home-Finder-Data](https://github.com/aymangamal74/Home-Finder-Data) |
| 03 | Shipments Data Modeling — Power BI Star Schema | Data modeling · Power BI, Power Query, DAX, RLS | [Shipments-Data-Modeling](https://github.com/aymangamal74/Shipments-Data-Modeling) |
| 04 | Personal Finance Management Database | Database design · SQL, SQLite, triggers | [SQL-CS50](https://github.com/aymangamal74/SQL-CS50) |
| 05 | Movie Data Correlation Analysis | Exploratory analysis · Python, Pandas, Matplotlib | [Correlation in Python](https://github.com/aymangamal74/Projects/tree/main/Correlation%20in%20Python) |
| 06 | AI & ML Driven Companies in Egypt | Data research · curation and organization | [AI-ML-Driven-Companies-In-Egypt](https://github.com/aymangamal74/AI-ML-Driven-Companies-In-Egypt) |

---

## Repository Structure

```text
ayman-gamal-portfolio/
├── index.html                      # Single-page portfolio (HTML + inline CSS/JS)
├── og-image.png                    # 1200×630 social sharing preview
├── ayman-gamal.webp                # Portrait image asset
├── favicon.png                     # Site icon
├── portfolio-qr.png                # QR code pointing to the live portfolio
├── robots.txt                      # Search crawler rules
├── sitemap.xml                     # Sitemap for search engines
├── README.md                       # This file
└── .github/
    └── workflows/
        └── deploy-pages.yml        # GitHub Pages deployment workflow
```

---

## Tech Stack

- **HTML5** — single self-contained page with semantic sections
- **CSS3** — custom properties, grid/flexbox, responsive breakpoints, smooth scroll, fade-in animation
- **Vanilla JavaScript** — `IntersectionObserver` reveal-on-scroll (with `<noscript>` fallback)
- **Google Fonts** — Manrope, DM Sans, DM Mono
- **GitHub Pages + GitHub Actions** — automatic deployment on every push to `main`

---

## Local Preview

No build tools are required. Either open `index.html` directly in a browser, or serve the folder locally:

```bash
# Python 3
python -m http.server 8000

# then open http://localhost:8000
```

---

## Deployment

Every push to the `main` branch triggers [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml), which uploads the repository root and publishes it to GitHub Pages.

To publish manually, go to **Actions → Deploy portfolio to GitHub Pages → Run workflow** (or push any change to `main`).

---

## Updating Content

- **Add or edit a project** — duplicate an `<article class="project fade">` block in `index.html`, update the link, number, category, title, description and tags. The card tints cycle via `.project:nth-child(n)` in the inline CSS; add a new rule if you go beyond six cards. For a secondary link inside a card (like the Fabric **Live report** pill), use `<a class="project-live">` — it sits above the full-card overlay via `z-index` and `pointer-events:auto`.
- **Update the social preview** — replace `og-image.png` (1200×630) and keep the `og:image` / `twitter:image` URLs in `<head>` pointing to it.
- **Update contact details or links** — edit the contact section and the JSON-LD block in `<head>` so search metadata stays in sync.
- **Regenerate the QR code** — replace `portfolio-qr.png` if the site URL ever changes.

---

## Author

**Ayman Gamal** — Data Analyst

- GitHub: [@aymangamal74](https://github.com/aymangamal74)
- LinkedIn: [aymangmal](https://www.linkedin.com/in/aymangmal/)
- Email: [ayman7gamal@gmail.com](mailto:ayman7gamal@gmail.com)
