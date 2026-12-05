# Bowl & Bloom

A single-page website for a health-focused cafe serving high-protein bowls, yogurt bowls, oat bowls, toasts and drinks. Every menu item shows its calories, protein and fat next to the price.

**Live demo:** https://nexshivi.github.io/Menu-app/

## Features

- **Scroll-driven hero:** a coconut-shell bowl illustration starts half off-screen on the left and sweeps across the page in an arc as you scroll
- **Animated stats:** protein per bowl, fat per bowl and added sugar appear one at a time as the bowl moves
- **Ingredient ribbon:** an endless scrolling strip of ingredients (Olive Oil, Egg, Vegan, Nuts, Seeds, Whole Foods, High Protein), each with a matching icon
- **Philosophy section:** "Fuel Your Best Self" explains how the food is made, with details on fat sources, clean preparation and fresh daily cooking
- **Tabbed menu:** five categories (Yogurt Bowls, Drinks, Toasts, Protein Bowls, Oat Bowls) with a soft green highlight that slides between tabs
- **Nutrition on every dish:** calories, protein and fat listed alongside the price, with dietary tags such as Veg and Vegan
- **Build Your Bowl form:** quick-pick options (high protein boost, low carb swap, nut-free, vegan, extra veggies) and a free-text field for special requests
- **Dropdown navigation:** a spoon, knife and butter-knife icon opens the site menu
- **Smooth animations:** scroll reveals and staggered menu items, reduced automatically for users who prefer less motion
- **Responsive design:** works on phones, tablets and desktops

## Tech Stack

- **HTML5** for structure and semantic markup
- **CSS3** with custom properties, grid, flexbox, `position: sticky` and CSS masks
- **Vanilla JavaScript** using `IntersectionObserver` for scroll reveals and a scroll-linked animation for the hero bowl
- **Inline SVG** for the bowl illustration and all icons, so there are no image files to load
- No frameworks, libraries or build tools

## Fonts

All loaded from Google Fonts:

| Font | Used for |
| --- | --- |
| Fraunces | Headings and dish names |
| Jost | Body text |
| JetBrains Mono | Prices, nutrition values, labels and buttons |

## Color Palette

| Name | Role |
| --- | --- |
| Warm cream (`--cream`) | Page background |
| Cocoa brown (`--cocoa-deep`) | Headings, dark sections and the bowl |
| Matcha green (`--matcha-deep`, `--matcha-soft`) | Primary accent and the menu tab highlight |
| Lavender (`--lavender-deep`) | Secondary accent |

## Project Structure

```
Menu-app/
├── index.html    # the whole site: markup, styles and scripts
└── README.md
```

The site is a single self-contained file, which keeps it easy to host anywhere.

## Customizing

- **Colors:** edit the CSS variables at the top of the stylesheet.
- **Fonts:** change the Google Fonts link in the `<head>` and the `font-family` values in the CSS.
- **Menu items:** copy an existing `menu-item` block inside a `menu-grid` and edit the name, description, macros and price.
- **New menu category:** add a `tab` button in the `.tabs` block and a matching `menu-panel` with the same name. The sliding highlight picks it up automatically.
- **Hero scroll length:** change the height of `.hero-scroll` to make the bowl's journey slower or faster.
- **Stat timing:** the points where the three hero stats appear are set in `swipeThresholds` in the script.

## Notes

- The cafe details, menu items, prices and nutrition values are sample content. Replace them with your own.
- The Build Your Bowl form shows a confirmation message but doesn't send data anywhere. Connect it to a form service such as Formspree or Netlify Forms to receive requests.
- Fonts load from Google Fonts, so the first visit needs an internet connection.
