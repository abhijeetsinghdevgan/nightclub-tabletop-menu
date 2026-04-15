# Velvet Underground — Tabletop Menu UI

A touchscreen tabletop ordering system designed for the **Velvet Underground** nightclub. Built as a single self-contained HTML file with no external dependencies.

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## Preview

> Dark-themed luxury nightclub menu with gold accents, category tabs, item cards, and a live cart — designed for low-lit touchscreen environments.

---

## Features

- 6 menu categories — Cocktails, Shots, Mocktails, Bottle Service, Late Bites, Desserts
- Tap to add items with live quantity controls per card
- Live cart overlay with order total and "Send to Bar" action
- Popular and New item badges
- Toast notifications on add/order
- Fully self-contained — zero dependencies, no frameworks, no CDN calls
- Responsive grid layout — works on tablets and touchscreen displays

---

## File Structure

```
nightclub-tabletop-menu/
├── index.html       # Complete app — HTML, CSS, and JS in one file
└── README.md
```

---

## Usage

Just open `index.html` in any modern browser. No build step, no server required.

```bash
# Clone the repo
git clone https://github.com/abhijeetsinghdevgan/nightclub-tabletop-menu.git

# Open directly
cd nightclub-tabletop-menu
start index.html        # Windows
open index.html         # macOS
```

Or host it instantly with **GitHub Pages**:
> Settings → Pages → Branch: `main` → `/root` → Save

---

## Customisation

All menu data lives in the `MENU` object at the top of the `<script>` block in `index.html`. Each item follows this structure:

```js
{ 
  id: "c1", 
  icon: "🍸", 
  name: "Midnight Martini", 
  desc: "Vodka, elderflower, lychee, silver dust", 
  price: 16, 
  badge: "hot"   // "hot" | "new" | omit for none
}
```

To change the venue name, table number, or accent color, search for `VELVET`, `Table 12`, and `#e8c97a` in the file respectively.

---

## Design

| Property | Value |
|----------|-------|
| Theme | Dark — `#0d0d14` background |
| Accent | Gold — `#e8c97a` |
| Typography | System sans-serif |
| Target display | Tablet / touchscreen tabletop |

---

## Topics

`html` `css` `javascript` `html-projects` `menu-ui` `nightclub` `tabletop-ordering` `single-file-app`

---

## License

MIT — free to use and modify for personal or commercial projects.
