# Vinod Rai — Personal Portfolio & Landing Page

A modern, minimal, fast, and responsive personal website designed for deployment on **GitHub Pages**.

## 🚀 Features

- **Modern & Minimalist Aesthetic**: Clean typography, balanced whitespace, and subtle micro-interactions.
- **Dark & Light Mode**: Built-in toggle with automatic system theme detection and `localStorage` persistence.
- **Fully Responsive**: Seamless experience across mobile phones, tablets, and wide desktop screens.
- **Zero Build Dependencies**: Pure HTML5, modern CSS3 (Custom Properties & Flex/Grid), and Vanilla JS.
- **Interactive Components**:
  - Filterable Project Cards (AI/LLMs, Cloud & APIs, Web Apps)
  - Interactive Experience & Milestones Timeline
  - One-Click Email Copy with tooltip feedback
  - Working Contact Form & Direct mailto integration
  - Accessible Mobile Navigation Drawer
  - IntersectionObserver for scroll-aware active navigation links
- **Static GitHub Pages Ready**: Includes `.nojekyll` and semantic metadata for SEO & Open Graph sharing.

---

## 📁 Repository Structure

```text
├── index.html        # Main landing page entry point
├── style.css         # Main stylesheet (Design tokens, Light/Dark theme, Responsive queries)
├── script.js         # Interactive features (Theme toggle, filter, mobile nav, copy email)
├── favicon.svg       # Custom SVG monogram favicon
├── .nojekyll         # Tells GitHub Pages to bypass Jekyll processing
└── README.md         # Documentation and deployment instructions
```

---

## 🌐 Deploying to GitHub Pages (Step-by-Step)

1. **Push this repository to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Personal portfolio website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**:
   - Go to your repository on GitHub.
   - Navigate to **Settings** &rarr; **Pages** (in the left sidebar).
   - Under **Build and deployment** &rarr; **Source**, select **Deploy from a branch**.
   - Under **Branch**, select `main` and folder `/ (root)`.
   - Click **Save**.

3. **Visit Your Site**:
   - In 1–2 minutes, your site will be live at:
     `https://<your-username>.github.io/<your-repo-name>/` (or `https://<your-username>.github.io/` if using a user site repo).

---

## 💻 Local Preview

To test and preview locally:

### Option 1: Python Simple HTTP Server
```bash
python -m http.server 8000
```
Open [http://localhost:8000](http://localhost:8000) in your browser.

### Option 2: Direct File Open
Double-click `index.html` to open directly in any modern web browser.

---

## ✏️ Customization Guide

- **Personal Information & Bio**: Open [`index.html`](index.html) and search for `Vinod Rai` to update your name, title, bio, and experience.
- **Social Links**: Update GitHub, LinkedIn, and email URLs in [`index.html`](index.html).
- **Projects**: Edit or add project cards in the `<section id="projects">` section. Set `data-category="ai"`, `data-category="cloud"`, or `data-category="web"` for the interactive filter.
- **Color Palette & Theme**: Modify color hex values in the `:root` and `[data-theme="dark"]` blocks inside [`style.css`](style.css).
