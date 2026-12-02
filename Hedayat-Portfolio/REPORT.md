# Week 1 Report: Transforming a Wireframe into a Static Web Page

**Project:** Hedayat Portfolio
**Stack:** HTML5, CSS3 (no frameworks, no JavaScript)
**Files:** `index.html`, `style.css`, `REPORT.md`

---

## 1. Objective

Convert a portfolio wireframe into a fully responsive static web page using semantic HTML and well-organised CSS, then document the design decisions, layout strategy and challenges.

## 2. Wireframe Analysis

I broke the wireframe into the following layout regions:

| Region | Purpose | HTML element |
|---|---|---|
| Header + navigation | Brand and section links | `<header>`, `<nav>`, `<ul>` |
| Hero | First impression, headline, call to action | `<section id="home">`, `<aside>` |
| About | Personal introduction | `<section>`, `<article>` |
| Skills | Four skill cards with proficiency bars | `<section>`, `<article>` |
| Projects | Three project cards | `<section>`, `<article>` |
| Journey | Learning path | `<ol>` with `<time>` |
| Contact | Info and form | `<form>`, `<label>` |
| Footer | Links and copyright | `<footer>`, `<nav>` |

## 3. Semantic HTML Decisions

- One `<h1>` per page, with `<h2>` for sections and `<h3>` for cards, so the heading outline is logical.
- `<main>` wraps unique content; `<header>`, `<footer>` and `<nav aria-label="...">` give landmarks for screen readers.
- Each card is an `<article>` because it is self-contained.
- The timeline is an ordered list (`<ol>`) with `<time>` elements, since order matters.
- Every form field has a matching `<label for>`; progress bars use `role="img"` with an `aria-label`.
- A "Skip to content" link was added for keyboard users.
- Decorative elements are marked `aria-hidden="true"`.

## 4. CSS Organisation

`style.css` is divided into numbered, commented sections (tokens, reset, layout, header, hero, sections, cards, timeline, contact, footer, responsive, accessibility).

- **Design tokens:** colours, fonts, radius and spacing live in `:root` custom properties, so the theme can be changed in one place.
- **Naming:** short, descriptive class names (`.hero-grid`, `.skill`, `.project-body`).
- **Layout:** CSS Grid for page-level and card layouts, Flexbox for navigation, button rows and footers.
- **Fluid sizing:** `clamp()` for headings and section padding, and `min()` for the container width, which reduces the number of media queries needed.

## 5. Design Choices

- **Premium look:** deep navy background, gold accent (`#e6c27a`) and a violet-to-cyan gradient. Gold signals quality; the gradient adds energy.
- **Typography:** *Playfair Display* for headings (elegant, editorial) paired with *Inter* for body text (highly readable).
- **Depth:** glass-style cards (translucent surface, thin border, backdrop blur on the header) and soft shadows.
- **Micro-interactions:** card lift on hover, animated skill bars, floating code card, pulsing availability dot.

## 6. Responsiveness Strategy

Tested at desktop (1440px), laptop (1024px), tablet (820px), large phone (560px) and small phone (360px).

| Breakpoint | Changes |
|---|---|
| ≤ 1024px | Skills and projects go from 4 and 3 columns to 2 columns |
| ≤ 820px | Hamburger menu replaces the nav bar; hero, about and contact stack into one column |
| ≤ 560px | Single-column cards, full-width buttons, centred footer |

## 7. Challenges and Solutions

1. **Mobile menu without JavaScript.** The task is HTML and CSS only. I used a hidden checkbox with a `<label>` as the toggle and the `:checked ~` sibling selector to open the menu and animate the hamburger into an "X".
2. **Sticky header hiding section titles on anchor jumps.** Fixed with `scroll-padding-top` equal to the header height.
3. **Gradient text and underline layering.** The decorative underline sat behind the text incorrectly. A pseudo-element with `z-index: -1` and `position: relative` on the parent fixed this.
4. **Code preview overflowing on small phones.** Added `overflow-x: auto` on the `<pre>` so it scrolls inside the card instead of breaking the page width.
5. **Equal-height project cards.** Used a flex column on each card and `margin-top: auto` on the link so buttons align at the bottom.
6. **Accessibility vs. animation.** Added `prefers-reduced-motion` support to disable animations for users who need it, plus visible `:focus-visible` outlines.

## 8. Testing Checklist

- [x] Resized from 320px to 1920px with no horizontal scroll
- [x] Keyboard navigation works across all links and form fields
- [x] Heading hierarchy is valid (one `h1`, ordered `h2`/`h3`)
- [x] All images and decorative elements are handled (no missing alt text)
- [x] Reduced-motion preference respected

## 9. What I Learned

Planning the structure before styling saves time. Using CSS variables and `clamp()` kept the stylesheet short and consistent, and semantic HTML made accessibility much easier to build in from the start.

## 10. Future Improvements

- Add real project screenshots and links
- Add a light/dark theme toggle (will need JavaScript)
- Connect the contact form to a backend or form service
