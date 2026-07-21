# Homework 4: Decorative Effects and Animations (WebStudio)

An advanced, fully compliant HTML5/CSS3 landing page for WebStudio, focusing on vector graphics, complex decorative interactions, custom animations, and layout visual effects. This project marks the fourth milestone in the GoIT Fullstack curriculum.

## 🛠️ Key Technologies & Features

- **SVG Sprites**: All vector icons (Features, Team, and Footer networks) are consolidated into a single `icons.svg` file and referenced dynamically using `<svg><use>`.
- **Cubic-Bezier Transitions**: Every hover and focus effect (color, backgrounds, shadows) is fully animated using a strict timing function: `250ms cubic-bezier(0.4, 0, 0.2, 1)`. No generic `all` properties were used.
- **Active Navigation States**: Built-in indicator using a `::after` pseudo-element for the `.current` navigation link.
- **Sliding Card Overlay**: A custom content overlay in the Portfolio section that smoothly slides up from the bottom when hovering over individual grid items.
- **Premium Hero Backdrop**: Multi-layered background utilizing an overlay linear gradient combined with a centralized, cover-scaled hero graphic restricted to a max-width of `1440px`.

## 📁 Project Directory Layout

```text
goit-markup-hw-04/
├── css/
│   ├── main.css
│   ├── common.css
│   ├── header.css
│   ├── hero.css
│   ├── features.css
│   ├── team.css
│   ├── portfolio.css
│   └── footer.css
├── images/
│   ├── icons.svg        # SVG Sprite generated via Icomoon
│   ├── hero-bg.jpg      # Optimized background image
│   ├── team-1.jpg...    # Content images
│   └── portfolio-1.jpg...
└── index.html
```
