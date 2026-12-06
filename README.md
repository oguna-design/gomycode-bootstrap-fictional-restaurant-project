# 🔥 Kuni Grill: Restaurant Landing Page

A responsive one-page website for **Kuni Grill**, a fictional wood-fire grill in Kilimani, Nairobi. Built with **Bootstrap 5** and its grid system for the GoMyCode Full Stack *Bootstrap & Grid System* checkpoint.

**Live site:** _add your GitHub Pages link here_

---

## Sections

| Section | What it does |
|---|---|
| **Navbar** | Sticky dark bar: restaurant name on the left, links (Home, Menu, About Us, Contact) on the right. Collapses into a burger menu on small screens. |
| **Hero** | Full-screen food photo with a dark overlay, a centred heading, an intro line and a "See the menu" button. |
| **Menu** | 6 dishes as cards. Each card has a photo, a tag (Chef's pick / Slow-fire / Vegetarian), a title, a price and a description. |
| **About Us** | Two-column layout: restaurant photo on one side, the story plus 3 quick stats on the other. |
| **Contact** | Location, opening hours and phone number next to a booking form (name, email, message, submit) with built-in browser validation. |
| **Footer** | Copyright line and social media icons. |

## Responsive layout

No custom media queries. All the responsiveness comes from Bootstrap's breakpoints.

| | Phone (< 768px) | Tablet (≥ 768px) | Laptop (≥ 992px) |
|---|---|---|---|
| Navbar | burger menu | burger menu | full links |
| Menu cards | 1 per row | 2 per row | 3 per row |
| About Us | stacked | side by side | side by side |
| Contact | stacked | stacked | info + form side by side |
| Footer | stacked, centred | one row | one row |

## Bootstrap features used

- **Grid:** `container`, `row`, `col`, `col-md-6`, `col-lg-5` / `col-lg-7`, `row-cols-*`, responsive gutters (`g-4 g-lg-5`), and a grid nested inside a column
- **Components:** navbar with collapse (burger menu), cards, badges, buttons, form controls
- **Utilities:** flexbox (`d-flex`, `justify-content-*`, `align-items-*`, `flex-column flex-md-row`), spacing, typography (`display-*`, `lead`, `fw-*`), shadows and rounded corners
- **Bootstrap Icons** for the logo, contact details and social links

## Custom styling

Bootstrap handles layout and components. A small `css/style.css` adds the restaurant's own look:

- **Brand colours** as CSS variables: ember orange `#e8590c` and a warm cream background `#fff8f1`
- **Fonts:** *Playfair Display* for headings, *Inter* for body text (Google Fonts)
- Custom `.btn-ember` button and `.text-ember` text colour
- Hero background image with a dark gradient overlay
- Fixed-height, cover-cropped menu photos so every card lines up

## Built with

- HTML5
- CSS3
- [Bootstrap 5.3](https://getbootstrap.com/)
- [Bootstrap Icons](https://icons.getbootstrap.com/)
- [Google Fonts](https://fonts.google.com/)

## Run it locally

1. Clone the repo.
2. Open `index.html` in a browser, or use the VS Code **Live Server** extension.

You need an internet connection, because Bootstrap, the fonts and the photos all load from the web.

## Project structure

```
├── index.html
├── css/
│   └── style.css
└── README.md
```

## Credits

- Food and interior photos from [Unsplash](https://unsplash.com/)
- Kuni Grill is a made-up restaurant. The address, phone number and stats are placeholders.

---

Built by **Enoch Oguna** as part of the GoMyCode Full Stack program.
