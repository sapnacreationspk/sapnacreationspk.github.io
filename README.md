# 🎨 Sapna Creations

**Premium Handmade Pencil Sketches — Portfolio & Order Website**

> *every sketch is a story*

A modern, single-page portfolio and order site for Sapna Creations — a handmade pencil sketch brand. Built to be fast, beautiful, and easy to maintain.

---

## 🌐 Live Site

**[https://sapnacreationspk.github.io](https://sapnacreationspk.github.io)**

---

## ✨ Features

- 🎨 **Premium dark luxury design** with gold accents and glassmorphism
- 🖼️ **Masonry gallery** with 3D tilt, lightbox, and keyboard navigation
- 📱 **Fully responsive** — mobile, tablet, desktop, iOS, Android, Mac, PC
- ⚡ **Animated background** — aurora gradients, floating particles
- 🎯 **Custom cursor** — gold dot and ring with magnetic hover
- 💬 **Interactive FAQ** — click-to-expand accordion
- 📜 **Hidden Terms & Conditions** — collapsed inside FAQ section
- 🛒 **Daraz + WhatsApp** order buttons with glow effects
- 🤝 **Social links** — Facebook, Instagram, TikTok, Pinterest
- 🏆 **SEO ready** — JSON-LD structured data, meta tags, robots
- ♿ **Accessible** — ARIA labels, keyboard navigation, focus styles
- 🎞️ **Smooth reveal animations** — scroll-triggered fade and slide effects
- ✨ **Testimonials marquee** — infinite auto-scroll

---

## 📁 File Structure

```
sapna-creations/
├── index.html          ← Complete website (single file)
├── images/
│   ├── logo.jpg        ← Brand logo (circular, min 300×300px)
│   ├── sample1.jpg     ← Sketch gallery images
│   ├── sample2.jpg
│   └── ...
├── README.md           ← This file
└── HOW-TO-UPDATE.md    ← Guide for adding samples & editing
```

---

## 🚀 Deploying to GitHub Pages

### First Time Setup

1. **Create a GitHub account** at [github.com](https://github.com) if you don't have one.

2. **Create a new repository** named exactly:
   ```
   sapnacreationspk.github.io
   ```
   *(Your username + `.github.io` — this is the free GitHub Pages domain)*

3. **Upload your files** — drag and drop into the repository:
   - `index.html`
   - `images/` folder (with your logo and sketch samples)
   - `README.md`
   - `HOW-TO-UPDATE.md`

4. **Enable GitHub Pages:**
   - Go to your repository → **Settings** → **Pages**
   - Under **Source**, select **Deploy from a branch**
   - Choose **main** branch and **/ (root)** folder
   - Click **Save**

5. **Wait 1–2 minutes**, then visit:
   ```
   https://sapnacreationspk.github.io
   ```

---

### Updating the Site After Changes

Whenever you update `index.html` or add new images:

1. Go to your GitHub repository
2. Click **Add file → Upload files** (or edit directly on GitHub)
3. Upload the changed file(s)
4. Commit with a message like `"Added new sketch sample"`
5. The site updates automatically in about 1–2 minutes

---

### Updating via Git (Advanced)

If you use Git on your computer:

```bash
git add .
git commit -m "Added sketch sample7"
git push origin main
```

---

## ⚙️ Configuration Checklist

Before going live, update these items in `index.html`:

| Item | Where to Find | What to Change |
|------|---------------|----------------|
| **WhatsApp number** | Search `wa.me/923000000000` | Replace with your real number |
| **Daraz link** | Search `s.daraz.pk/s.bCbPu` | Replace with your store link |
| **Social URLs** | Contact section | Update all 4 profile links |
| **Logo image** | `images/logo.jpg` | Replace with your actual logo |
| **Sketch samples** | `GALLERY` array in `<script>` | Add your real sketch filenames |
| **Testimonials** | `TESTIMONIALS` array | Add real customer reviews |

---

## 📸 Adding Sketch Samples

See **[HOW-TO-UPDATE.md](./HOW-TO-UPDATE.md)** for the full step-by-step guide.

**Quick summary:**

1. Put image in `images/` folder (e.g., `images/sample7.jpg`)
2. Add entry to `GALLERY` array in `index.html`:
   ```javascript
   { img:'images/sample7.jpg', title:'Custom Portrait — Sketch #007' },
   ```
3. Upload both files to GitHub

---

## 🛠️ Built With

| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 | Styling, animations, glassmorphism |
| Vanilla JavaScript | Interactivity, gallery, cursor |
| GSAP (CDN) | Scroll animations |
| Google Fonts | Cormorant Garamond + Inter typography |
| Canvas API | Animated background particles |

No build tools required. No npm. No frameworks. Just open `index.html`.

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--gold` | `#c8a96e` | Primary accent, buttons, highlights |
| `--cream` | `#f4f0e8` | Headings, important text |
| `--ink` | `#0a0a14` | Background |
| `--text` | `#c8c4bc` | Body text |
| `--glass-bg` | `rgba(255,255,255,0.03)` | Card backgrounds |
| Display font | Cormorant Garamond | Headings, elegant serif |
| Body font | Inter | Body copy, UI text |

---

## 📱 Social Media

All handles: **@sapnacreationspk**

| Platform | Link |
|----------|------|
| Facebook | [facebook.com/sapnacreationspk](https://facebook.com/sapnacreationspk) |
| Instagram | [instagram.com/sapnacreationspk](https://instagram.com/sapnacreationspk) |
| TikTok | [tiktok.com/@sapnacreationspk](https://tiktok.com/@sapnacreationspk) |
| Pinterest | [pinterest.com/sapnacreationspk](https://pinterest.com/sapnacreationspk) |

---

## 📄 License

© 2025 Sapna Creations — All rights reserved.

This website is the property of Sapna Creations. The design, code, and content may not be reproduced or reused without permission.

---

*Crafted with ✏️ and passion.*
