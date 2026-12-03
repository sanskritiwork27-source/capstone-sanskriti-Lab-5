# LedgerLine – Fintech Dashboard

**Web Development I – Lab Assignment 5**
**Theme:** Fintech Dashboard – a landing page and dashboard UI for a business payments product.

**Student:** Sanskriti | B.Tech AIML – Section D

---

## Overview

LedgerLine is a responsive, single-page website for a fictional business payments product. It combines a marketing landing page (hero, features, pricing, FAQ, contact) with a dashboard-style UI (balance sidebar, transaction cards, cash-flow analytics). It is built with plain HTML and CSS, with no frameworks and no build step.

## Sections Implemented

| Section | Details |
| --- | --- |
| **Header** | Logo, primary navigation, skip link and CTA button |
| **Hero** | Tagline, two buttons and a slide-in animation |
| **Stats bar** | Key numbers shown in a grid |
| **Features** | Feature cards in a grid layout |
| **Dashboard** | Balance sidebar (`aside`) and transaction cards |
| **Analytics** | Cash-flow chart inside a `figure` |
| **Pricing** | Three plans: Starter, Growth, Scale |
| **FAQ** | Accordion using `details` / `summary` |
| **Contact form** | Labels, `required` fields and placeholders |
| **Footer** | Contact links and social links |

## Layout Techniques

- **Flexbox:** header, hero, transaction rows, footer
- **CSS Grid:** stats bar, feature cards, pricing, dashboard layout
- **CSS variables** in `:root` for colours, spacing and fonts
- **Relative units:** `rem` and `%` for scalable sizing
- **Google Fonts:** Fraunces (headings) and Manrope (body)

## Responsive Breakpoints

| Breakpoint | Changes |
| --- | --- |
| `≥ 1440px` | Larger root font size for big screens |
| `≤ 768px` | Single-column grids and stacked header |
| `≤ 480px` | Full-width buttons |

## Accessibility

- Skip link to jump straight to the main content
- Semantic HTML (`header`, `nav`, `main`, `aside`, `figure`, `footer`)
- Form inputs paired with `label` elements
- Respects `prefers-reduced-motion` by turning off animations for users who ask for it

## Project Structure

```
ledgerline/
├── index.html
├── style.css
├── images/
│   ├── hero.jpg
│   └── analytics.jpg
├── screenshot-desktop.png
├── screenshot-mobile.png
└── README.md
```

## How to View

1. Download or clone the repository.
2. Open `index.html` in any modern browser. No build step is needed.
3. Optional: publish it with **GitHub Pages** (Settings → Pages → select the `main` branch).

## Images

Add your own photos to the `images/` folder as `hero.jpg` and `analytics.jpg`. Compress them to about 100–200 KB each so the page loads quickly.

## Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop view](screenshot-desktop.png) | ![Mobile view](screenshot-mobile.png) |

> Add `screenshot-desktop.png` and `screenshot-mobile.png` to the project folder before submitting.

## Tech Stack

HTML5 · CSS3 (Flexbox, Grid, custom properties, media queries) · Google Fonts