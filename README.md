# Salv design system

Static HTML and CSS for prototyping SendSmart compliance screens. There is no build step. GitHub Pages serves the `main` branch from the repository root.

Catalogue: https://mpalopaal.github.io/design-system/

Alerts screen: https://mpalopaal.github.io/design-system/prototypes/alerts.html

Configuration: https://mpalopaal.github.io/design-system/prototypes/configuration.html

## Make a new prototype

1. Copy `prototypes/_template.html` to `prototypes/your-view.html`.
2. Change the `<title>` and the `<h1 class="page-title">`.
3. On the sidebar link for this view, add `is-active` and `aria-current="page"`. Point its `href` at the new file.
4. Replace the empty state inside `<div class="content">`. Use the classes from `components.css`. The docs page lists each one with HTML you can copy.
5. Icons come from the sprite at the top of the template:

```html
<svg class="icon" aria-hidden="true"><use href="#i-search"></use></svg>
```

6. Commit and push to `main`. Open the page at `https://mpalopaal.github.io/design-system/prototypes/your-view.html`.

Platform / Bridge in the sidebar swaps the nav and shows the Bridge wordmark. Current / Concept v2 in the top bar is a visual switch. A concept-only tweak can target `.app:has(input[value="v2"]:checked)`.

## Files

| File | What it is |
| --- | --- |
| `tokens.css` | Colors, type, spacing, radius, shadow |
| `components.css` | App shell and UI components |
| `index.html` | Documentation, with live examples and copy-paste snippets |
| `prototypes/_template.html` | Blank shell to copy |
| `prototypes/alerts.html` | Alerts list built only from the system |
| `prototypes/configuration.html` | Configuration, with compact setup cards |
| `fonts/` | Inter and Yellowtail, SIL Open Font License |

Colors and type were sampled from the product screenshots: dark sidebar `#2d2d3c`, page `#f9fbfd`, primary blue `#5078d7`, and the status chips for New, Pending, Closed, Completed, Urgent, and Completed with errors.
