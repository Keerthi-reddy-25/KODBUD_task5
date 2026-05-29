# 📰 Folio — A Modern Static Blog

A beautifully crafted, fully responsive static blog webpage built with pure **HTML5** and **CSS3**. Designed with an editorial/warm-minimal aesthetic using elegant typography, smooth animations, a full article modal, real photography, and a dark/light mode toggle.

---

## 📁 Project Structure

```
folio-blog/
├── index.html       # Main HTML file
├── style.css        # All styles (CSS variables, layout, animations)
└── README.md        # Project documentation
```

---

## ✨ Features

### Layout & Sections
- **Sticky Navbar** — Logo, navigation links, subscribe button, theme toggle, and mobile hamburger menu
- **Hero Section** — Full-height with animated headline, decorative gradients, noise texture, and a scrolling marquee tape
- **Featured Post Card** — Two-column editorial card with a real cover photo and "Editor's Pick" badge
- **Blog Grid** — 3 responsive post cards with real Unsplash photos, category tags, author info, and hover effects
- **Full Article Modal** — Opens on "Read Article" with a complete long-form essay, inline images, pull quotes, callout boxes, and an author bio
- **Newsletter Section** — Dark call-to-action card with inline email signup form
- **Footer** — Four-column grid with social icons, site links, and copyright

### Article Modal Features
- 📖 **Full article body** — Lead paragraph, multiple sections, blockquote, callout box, numbered list
- 📸 **Two inline article images** — Bleed-width editorial figures with captions
- 📊 **Reading progress bar** — Accent-colored bar tracks scroll position
- 🏷️ **Topic tags** — Design, Typography, UX, Visual Design, Branding
- 👤 **Author bio card** — Avatar, bio text, and social links
- 🔗 **Share buttons** — Twitter/X, LinkedIn, copy link
- ⬅️ **Back to Blog** and **Next Article** navigation

### Design & UX
- 🌗 **Dark / Light Mode** toggle with smooth CSS variable transitions
- 📱 **Fully Responsive** — breakpoints at 1024px, 768px, and 480px
- 🎞️ **Scroll-reveal animations** via Intersection Observer API (no library needed)
- 🖼️ **Real photography** — Unsplash images for all cards, hero banner, and inline article figures
- 🎨 **Category Tags** — color-coded for Design, Technology, Culture, and Craft
- 🖱️ **Hover effects** — card lift, image zoom, button glow, underline link animations
- 🔠 **Google Fonts** — Cormorant Garamond (display) + DM Sans (body)
- 🔡 **Font Awesome 6 icons** — for UI icons and social media links

---

## 🖼️ Images Used

All images are sourced from [Unsplash](https://unsplash.com) (free for personal and commercial use).

| Location | Description |
|---|---|
| Featured card | Minimalist white workspace with design tools |
| Blog card 1 | AI / technology abstract concept |
| Blog card 2 | Scenic open road for slow travel |
| Blog card 3 | Writer at a desk with notebook |
| Modal hero banner | Full-width minimalist workspace |
| Article inline #1 | Clean minimal desk setup |
| Article inline #2 | Elegant luxury interior |

---

## 🚀 Getting Started

No build tools or dependencies required. Just open the file in your browser.

### Option 1 — Open Directly
```bash
# Double-click index.html
# OR open via terminal:
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

### Option 2 — Local Dev Server (recommended)
```bash
# Using VS Code Live Server — right-click index.html → "Open with Live Server"

# Using Python
python -m http.server 8000
# Visit: http://localhost:8000

# Using Node.js
npx serve .
# Visit: http://localhost:3000
```

> **Note:** A local server is recommended so images load correctly and no CORS issues occur.

---

## 🎨 Design System

### Color Palette

| Token              | Light Mode | Dark Mode  | Usage                    |
|--------------------|------------|------------|--------------------------|
| `--bg`             | `#faf8f4`  | `#111009`  | Page background          |
| `--bg-alt`         | `#f2ede4`  | `#1c1a16`  | Hero, alternate sections |
| `--surface`        | `#ffffff`  | `#201e19`  | Cards, navbar            |
| `--accent`         | `#c8622a`  | `#e07840`  | Buttons, highlights      |
| `--text-primary`   | `#1a1714`  | `#f0ece4`  | Headings, body text      |
| `--text-secondary` | `#6b6560`  | `#a09888`  | Subtitles, excerpts      |
| `--text-muted`     | `#a09890`  | `#5e5a54`  | Dates, labels            |

### Typography

| Font               | Role             | Weights       |
|--------------------|------------------|---------------|
| Cormorant Garamond | Display / Titles | 300, 400, 600 |
| DM Sans            | Body / UI        | 300, 400, 500 |

### Breakpoints

| Breakpoint | Width    | Layout Change                               |
|------------|----------|---------------------------------------------|
| Desktop    | >1024px  | 3-column grid, 2-column featured card       |
| Tablet     | ≤1024px  | 2-column grid, footer 2-col                 |
| Mobile     | ≤768px   | 1-column, hamburger nav, stacked hero       |
| Small      | ≤480px   | Single-column footer, stacked post footer   |

---

## 🧩 Technologies Used

| Technology              | Purpose                              |
|-------------------------|--------------------------------------|
| HTML5                   | Semantic page structure              |
| CSS3                    | Styling, animations, CSS variables   |
| Google Fonts            | Cormorant Garamond + DM Sans         |
| Font Awesome 6          | Icons (nav, footer, post meta)       |
| Unsplash               | Free photography for all images      |
| Intersection Observer API | Scroll-reveal animations           |
| Vanilla JavaScript      | Theme toggle, hamburger, modal       |

---

## 🛠️ Customization Guide

### Change the Accent Color
Edit the `--accent` variable in `:root` inside `style.css`:
```css
:root {
  --accent: #c8622a; /* Change to any color */
}
```

### Swap an Image
Replace the `src` of any `<img>` tag with your own URL or local file path:
```html
<!-- Featured card -->
<img src="your-image.jpg" alt="Description" class="post-img" />

<!-- Inside article body -->
<figure class="article-figure">
  <img src="your-inline-image.jpg" alt="Description" />
  <figcaption>Your caption here.</figcaption>
</figure>
```

### Add a New Blog Card
Copy one of the `<article class="blog-card">` blocks and update:
- The `<img src="...">` with your image URL
- The `category-tag` class and text
- Title, excerpt, author name, avatar initials, and date

### Add a New Article Modal
Duplicate the `<!-- ARTICLE MODAL -->` section, give it a new `id`, and wire up a new `openArticle()` call on any "Read" button.

### Add a New Color Theme
```css
[data-theme="sepia"] {
  --bg: #f5efe0;
  --accent: #8b5e3c;
  /* ...other tokens */
}
```
Then toggle it via `html.setAttribute('data-theme', 'sepia')` in JS.

---

## 📦 External Dependencies (CDN)

```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />

<!-- Font Awesome 6 -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />

<!-- Images (Unsplash CDN) -->
<!-- Loaded inline via <img src="https://images.unsplash.com/..."> -->
```

---

## 🌐 Browser Support

| Browser    | Support |
|------------|---------|
| Chrome 90+ | ✅ Full |
| Firefox 88+| ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+   | ✅ Full |
| IE 11      | ❌ Not supported |

---

## 📄 License

Open source and free to use for personal or commercial projects.

---

## 🙌 Credits

- Fonts by [Google Fonts](https://fonts.google.com)
- Icons by [Font Awesome](https://fontawesome.com)
- Photography by [Unsplash](https://unsplash.com)
- Built with ❤️ and good coffee
