# Featured Projects Showcase

A clean, responsive portfolio website built purely with **HTML and CSS** — no JavaScript. This project demonstrates core web fundamentals and front-end best practices.

## About the Website

This showcase displays six project cards in a responsive grid layout. It's designed to show:

- **Semantic HTML** – Proper use of `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, and `<footer>` tags for accessibility and SEO
- **Responsive Layout** – Mobile-first CSS with media queries (1 column on mobile → 2 columns on tablet → 3 columns on desktop)
- **CSS Grid & Flexbox** – Modern layout techniques for positioning and alignment
- **Typography & Spacing** – Clean visual hierarchy with consistent font sizing and margins
- **Color & Visual Design** – Gradient overlays, hover effects, and proper contrast
- **Pure CSS** – No JavaScript required; all interactivity comes from CSS hover states

## What You Can Learn

### HTML
- Semantic markup structure that improves accessibility and SEO
- Proper heading hierarchy (`<h1>` for site title, `<h2>` for sections, `<h3>` for cards)
- Article cards wrapped in `<article>` tags with nested semantic content
- Lists for categorizing tags

### CSS
- **CSS Grid** – Responsive multi-column layouts with `grid-template-columns`
- **Media Queries** – Breakpoints at 640px and 1024px for responsive design
- **Flexbox** – Navigation and tag layouts using `display: flex`
- **CSS Variables** – Reusable custom properties for colors and spacing (`--gap`, `--accent`, etc.)
- **Hover States** – Interactive feedback with `transform` and `box-shadow` transitions
- **Typography** – Using Google Fonts (Inter) for professional appearance
- **Box Model** – Proper use of padding, margins, and borders

### Design Principles
- Clean, minimal aesthetic with a white background
- Subtle color accents and gradients
- Consistent spacing and rhythm
- Accessibility-first approach (proper contrast, semantic tags)
- Mobile-first responsive design

## File Structure

```
HTMLCSS/
├── index.html      # Main HTML file with semantic structure
├── styles.css      # All CSS styling (responsive, no frameworks)
└── readme.md       # This file
```

## How to Run

### Option 1: Python Built-in Server (Recommended)

```bash
cd .../HTMLCSS
python3 -m http.server 8000
```

Then open your browser to:
```
http://localhost:8000
```

### Option 2: Node.js HTTP Server

If you have Node.js installed:

```bash
npx http-server
```

### Option 3: Live Server (VS Code Extension)

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Brave
- Mobile browsers (iOS Safari, Chrome Mobile)

## Responsive Breakpoints

- **Mobile** (< 640px) – Single column grid
- **Tablet** (640px–1024px) – Two-column grid
- **Desktop** (1024px+) – Three-column grid

Open the browser DevTools (F12) and resize the window to see the responsive behavior in action.

---

**Built as a refresher for HTML & CSS fundamentals — Day 3/100 of coding practice.**
