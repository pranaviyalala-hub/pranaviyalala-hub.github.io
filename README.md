# Pranavi Yalala — Portfolio

Personal portfolio of **Pranavi Yalala**, B.Tech Computer Science (AI & ML) student at VNR VJIET, building AI agents and generative-AI tools.

A single-page, dark-themed site with no build step and no framework: plain HTML, CSS and JavaScript.

## Sections

| Section | What it shows |
| --- | --- |
| **Hero** | Kinetic name animation and a rotating "I prompt / build / debug / ship AI agents" line |
| **About** | Bento cards: photo, bio, live IST clock, certification count, terminal card, Japanese card, **Resume** button |
| **Skills** | Type-specimen glyph grid of skills |
| **Certifications** | Filterable list; click a name to view the certificate |
| **Experience** | Scroll-driven timeline (education, student clubs, open source, internship) and hackathon cards with **Show Certificate** |
| **Projects** | CSS-3D book orbit: drag and throw books, click to open a case-study panel with tech stack and GitHub link, save projects to a shelf |
| **Contact** | "Say hi!" with letters that dodge the cursor, and a LinkedIn link |

The résumé viewer has a **Save as PDF** button that downloads `resume/Pranavi_Yalala_Resume.pdf`.

## Project structure

```
.
├── index.html          # the whole site (HTML, CSS, JS; profile photo embedded)
├── certs/              # certificate images opened from Certifications and Hackathons
├── resume/
│   ├── Pranavi_Yalala_Resume.pdf     # downloaded by "Save as PDF"
│   └── pranavi-yalala-resume-v2.jpg  # shown in the résumé viewer
├── .nojekyll           # tells GitHub Pages to serve files as-is
└── README.md
```

## Run locally

Open `index.html` in a browser, or serve the folder (recommended, so downloads and image loading behave like production):

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository (see below).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Updating content

All content lives in `index.html`:

- **Projects** — the `const B=[...]` array (title, subtitle, category, stats, colours, short note, long description, GitHub link, tech stack).
- **Skills** — the `const G=[...]` array.
- **Certifications** — the `const CERT=[...]` array (name, issuer, date, image path).
- **Experience** — the `const E=[...]` array; **Hackathons** — the `const HK=[...]` array.
- **Résumé** — replace the two files in `resume/`. If you rename the image, update its path in `index.html` (search for `resume/`).

## Tech

HTML · CSS (3D transforms, container queries) · vanilla JavaScript (spring physics in a single `requestAnimationFrame` loop) · Google Fonts (Dela Gothic One, Zen Maru Gothic, Inter, Inter Tight, Young Serif, Familjen Grotesk, JetBrains Mono)

## Links

- LinkedIn: [pranavi-yalala-a5a5a6378](https://www.linkedin.com/in/pranavi-yalala-a5a5a6378/)
- GitHub: [pranaviyalala-hub](https://github.com/pranaviyalala-hub)

© 2026 Pranavi Yalala
