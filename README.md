# Joshua Ly — Portfolio Website

A premium, responsive single-page portfolio built with **HTML5, CSS3, and vanilla JavaScript**. No build step required — deploy straight to **GitHub Pages**.

## ✨ Features

- **Premium blue/cyan design** with gradient accents and glow effects
- Fully responsive (desktop, tablet, mobile)
- Sections: Hero, Capabilities, About, Projects, Experience Timeline, Skills, Achievements, Contact
- Smooth scroll-spy navigation with animated active indicator
- Scroll-reveal animations with `IntersectionObserver`
- Scroll progress bar and back-to-top button
- Animated avatar with pulse ring
- Availability badge with live pulse dot
- Contact form (client-side — connect to a backend/Formspree for production)
- SEO: Open Graph, Twitter Cards, JSON-LD structured data
- Accessibility: Skip-to-content link, `aria` labels, `prefers-reduced-motion` support
- Print stylesheet
- Zero dependencies — just open and deploy

## 📁 Project Structure

```
github_website/
├── index.html      # Full page markup and content
├── style.css       # Premium blue/cyan theme, responsive layout
├── script.js       # Navigation, scroll-spy, animations, form
├── avatar.jpg      # Profile photo
├── hero-bg.jpg     # Hero background image
├── favicon.svg     # Browser tab icon (JL initials)
├── og-image.png    # Social media preview image
├── resume.pdf      # Downloadable resume
└── README.md       # This file
```

## 🚀 Deploying to GitHub Pages

### 1. Create a GitHub repository
- Go to [github.com/new](https://github.com/new)
- Name it `Josh986.github.io` for a user site, or any name (e.g. `portfolio`) for a project site

### 2. Push this code
```bash
cd github_website
git remote add origin https://github.com/Josh986/Josh986.github.io.git
git branch -M main
git add .
git commit -m "Deploy Joshua Ly portfolio"
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to your repository **Settings → Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose **`main`** branch, **`/ (root)`** folder → **Save**
4. Your site will be live at `https://Josh986.github.io/` within ~1 minute

## 🔧 Customization

- **Colors**: Edit `:root` CSS variables in `style.css`
- **Content**: All text is in `index.html` — edit sections directly
- **Contact form**: The form currently simulates sending. To make it real:
  - Use [Formspree](https://formspree.io/) — change the form action to your Formspree URL
  - Or connect to your own backend API

## 💻 Running Locally

```bash
# Python 3
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or just open `index.html` directly in your browser.

## 📄 License

© 2026 Joshua Ly. All rights reserved.
