# Austine Okoye — Portfolio (single-page edition)

A fast, dependency-free personal portfolio for **Austine Okoye**, full-stack developer and AI builder based in Nigeria. The whole site is one hand-written `index.html` file: no framework, no build step, no backend.

> **Live site:** my current portfolio is the 3D edition at **[austine-okoye.vercel.app](https://austine-okoye.vercel.app)**. This repository holds the earlier single-page version, kept as a lightweight, open template.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting started](#getting-started)
- [Customising it for yourself](#customising-it-for-yourself)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

The page introduces who I am and what I build, then walks a visitor through four sections:

| Section | Anchor | What it shows |
|---|---|---|
| Projects | `#projects` | Cards for selected projects, each with a category, short description and stack tags |
| Skills & tools | `#skills` | Languages, frontend, backend & database, and AI/ML tools |
| Experience | `#experience` | Work, freelance, volunteer and education timeline |
| Contact | `#contact` | Email, GitHub, LinkedIn and Fiverr links |

## Features

- **Single file:** HTML, CSS and JavaScript all live in `index.html`, so it loads in one request (plus Google Fonts).
- **Responsive:** a breakpoint at 820px reflows the layout for phones and small tablets.
- **Scroll reveal:** sections animate in as they enter the viewport, using the browser's `IntersectionObserver` (no libraries).
- **Sticky navigation** with in-page anchors and a "Hire me" call to action.
- **Zero dependencies:** nothing to install, nothing to build.

## Tech stack

| Layer | Tools |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, flexbox, grid, media queries) |
| Behaviour | Vanilla JavaScript (ES6) |
| Fonts | Google Fonts |

## Prerequisites

- Any modern browser (Chrome, Firefox, Safari, Edge).
- Optional: a local static server if you want live reload, such as the VS Code Live Server extension, or Python 3 / Node.js for the commands below.

## Getting started

```bash
git clone https://github.com/The-Geek-dev/Portfolio.git
cd Portfolio
```

Then either open `index.html` directly in your browser, or serve the folder:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

and visit `http://localhost:8000` (or the port `serve` prints).

## Customising it for yourself

Everything is in `index.html`:

1. **Text and links:** edit the hero, project cards, skills, experience and contact sections directly in the markup.
2. **Colours and fonts:** change the CSS custom properties near the top of the `<style>` block, and the Google Fonts link in `<head>`.
3. **Projects:** copy an existing project card and change its category, title, description and tags.
4. **Contact links:** replace the email, GitHub, LinkedIn and Fiverr URLs in the contact section and footer.

## Project structure

```
Portfolio/
├── index.html   # The entire site: markup, styles and scripts
├── LICENSE      # MIT License
└── README.md
```

## Deployment

Because it's a static page, it can be hosted anywhere that serves files:

- **GitHub Pages:** Settings → Pages → deploy from the `main` branch, root folder.
- **Vercel / Netlify:** import the repo with no build command and `.` as the output directory.

## Known limitations

- Content is hard-coded, so every update means editing HTML by hand.
- Some details on this edition (figures, dates and project list) are from an earlier point in time. The up-to-date version is the live site linked above.
- No dark/light theme toggle and no contact form; the contact section uses links only.

## Contributing

Suggestions and fixes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or open a pull request.

## License

Released under the [MIT License](LICENSE). You're free to use this page as a starting point for your own portfolio; please replace my personal details and content with yours.

## Contact

**Austine Okoye**

- Portfolio: [austine-okoye.vercel.app](https://austine-okoye.vercel.app)
- GitHub: [@The-Geek-dev](https://github.com/The-Geek-dev)
- LinkedIn: [linkedin.com/in/austine-okoye](https://linkedin.com/in/austine-okoye/)
- Fiverr: [fiverr.com/austine_okoye](https://www.fiverr.com/austine_okoye)
