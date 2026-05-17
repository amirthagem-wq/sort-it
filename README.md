# ⟳ Sort It — Recycling Literacy App

> **One item. One verdict. One reason to remember.**

Sort It is a lightweight, single-page web application that helps users make confident recycling decisions. Enter any household item and get an instant, guided verdict — with a clear reason and a fact to help it stick.

![Sort It Preview](./preview.png)

---

## ✨ Features

- 🔍 **Instant search** — type any item (pizza box, battery, cling film) and get matched results in real time
- 🗂 **Category filters** — browse by Paper, Glass, Metal, Plastic, Organic, or Special Waste
- 🌿 **Decision tree** — step-by-step questions guide you to the correct bin when it isn't obvious
- ✅ **Clear verdicts** — colour-coded results with a plain-language reason and confidence indicator
- 📋 **My Log** — save items to a personal recycling history, with print-sheet support
- 💡 **Daily tip** — a rotating recycling fact on every visit
- 🎲 **Surprise me** — discover a random item and learn something new
- 📱 **Responsive** — works on mobile, tablet, and desktop

---

## 🚀 Getting Started

No build step. No dependencies. Just open the file.

### Option 1 — Open locally

```bash
git clone https://github.com/<your-username>/sort-it.git
cd sort-it
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

### Option 2 — Live Server (VS Code)

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
2. Right-click `index.html` → **Open with Live Server**

### Option 3 — Deploy to GitHub Pages

```bash
# In your repository settings:
# Settings → Pages → Source → Deploy from branch → main → / (root)
```

Your app will be live at `https://<your-username>.github.io/sort-it/`

---

## 📁 Project Structure

```
sort-it/
├── index.html        # Main application shell
├── styles.css        # All styles (custom properties, layout, components)
├── script.js         # App logic (search, decision tree, history, share)
└── README.md
```

> **Note:** `styles.css` and `script.js` are referenced in `index.html`. Add them to the repository root alongside `index.html`.

---

## 🛠 Tech Stack

| Layer      | Choice |
|------------|--------|
| Markup     | Semantic HTML5 |
| Styling    | Vanilla CSS (custom properties, CSS Grid, Flexbox) |
| Logic      | Vanilla JavaScript (ES2020+, no frameworks) |
| Fonts      | [Fraunces](https://fonts.google.com/specimen/Fraunces) + [Syne](https://fonts.google.com/specimen/Syne) via Google Fonts |
| Storage    | `localStorage` (recycling log persists across sessions) |

---

## ♿ Accessibility

- Full keyboard navigation (`/` shortcut to focus search)
- ARIA roles, labels, and `aria-live` regions for screen readers
- Sufficient colour contrast on all verdict states
- Responsive font sizing using `clamp()`

---

## 🌍 Customisation

Recycling rules differ by council/municipality. The item database lives in `script.js`. Each entry follows this shape:

```js
{
  id: "pizza-box",
  name: "Pizza Box",
  category: "paper",
  tags: ["cardboard", "greasy", "food-contaminated"],
  verdict: "recycle",          // "recycle" | "general" | "special" | "compost"
  confidence: 0.85,
  reason: "Remove heavily soiled parts; clean cardboard is recyclable.",
  dyk: "Cardboard makes up around 10% of household waste by weight.",
  tree: [/* optional decision-tree nodes */]
}
```

---

## 📜 License

[MIT](./LICENSE) © 2025 — free to use, fork, and adapt.

---

## 🤝 Contributing

Pull requests are welcome! Please open an issue first to discuss significant changes.

1. Fork the repository
2. Create your feature branch: `git checkout -b feat/amazing-feature`
3. Commit your changes: `git commit -m 'feat: add amazing feature'`
4. Push to the branch: `git push origin feat/amazing-feature`
5. Open a Pull Request
