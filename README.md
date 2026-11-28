# ✦ Aesthetic Studio

**A little randomness. A lot of inspiration.**

Aesthetic Studio is a responsive, browser-based design tool for discovering harmonious color palettes and complementary font pairings. It brings color, typography, live previews, contrast checking, and developer-friendly exports together in one creative workspace.

Built for designers, front-end developers, creative students, and anyone looking for inspiration for their next project.

## Features

### 🎨 Color palette generator

- Generate five-color palettes with Primary, Secondary, Accent, Background, and Text roles.
- Explore 12 aesthetic categories, or select **Surprise Me** for a random style.
- Choose from five color harmony schemes: Monochromatic, Analogous, Complementary, Split-complementary, and Triadic, or use Automatic selection.
- Edit individual colors using the color picker, lock favorite colors, and regenerate the remaining palette.
- Copy individual HEX codes or the entire palette.

### ✒️ Typography playground

- Discover curated heading and body font pairings from Google Fonts.
- Explore serif, sans-serif, display, monospace, and handwriting fonts.
- Adjust font weights and edit typography specimens.
- Lock, copy, or regenerate individual fonts, or generate an entirely new pairing.

### 🖼️ Interactive live preview

- See colors and typography applied instantly to a miniature print studio website called **Fieldwork**.
- Preview headings, body text, buttons, cards, and SVG artwork in context.
- Customize the preview's heading and body copy.
- Explore interactive gallery previews.

### ♡ Favorites and history

- Save complete aesthetics for later use.
- Restore, rename, or delete saved designs.
- Undo and redo changes with up to 50 previous history snapshots.
- Preserve the current aesthetic, favorites, and theme preference using browser local storage.

### ◐ Accessibility and appearance

- Check color contrast ratios using WCAG 2 relative luminance calculations.
- View a detailed contrast report for text, backgrounds, and button labels.
- Switch between independent light and dark interface themes.
- Enjoy responsive layouts, visible keyboard focus, accessible control labels, and reduced-motion support.
- On touch-first devices, keyboard shortcut help remains hidden until qualifying keyboard input is detected.

### ↓ Export options

| Format | Contents |
| --- | --- |
| CSS | Color variables, font families, font weights, and Google Fonts import |
| JSON | Structured aesthetic data, including colors, fonts, locks, and preview text |
| Google Fonts import | CSS import statement for the selected font pairing |

Copy exports to your clipboard or download them directly as `.css` or `.json` files.

## Aesthetic categories

| | | |
| --- | --- | --- |
| Minimalist | Pastel | Dark Academia |
| Nature Inspired | Retro | Futuristic |
| Luxury | Playful | Earthy |
| Editorial | Dreamy | Cyberpunk |

**Surprise Me** randomly selects a category for you.

## Built with

- **HTML5** — semantic markup and native dialogs.
- **CSS3** — custom properties, Grid, Flexbox, responsive layouts, themes, and transitions.
- **Vanilla JavaScript** — palette generation, curated font pairing, state management, history, and exports.
- **Google Fonts** — dynamically loaded typography.
- **SVG** — reusable icons and original preview illustrations.
- **Web Storage API** — browser-local persistence.
- **Clipboard and Blob APIs** — copying and downloading design assets.

## How to use

1. Select an aesthetic category or choose **Surprise Me**.
2. Click **Generate Aesthetic** to discover a new combination.
3. Refine the palette, harmony, font pairing, and font weights.
4. Lock any colors or fonts you want to keep before regenerating.
5. Review the live preview and contrast report.
6. Save your favorite combinations or export them for another project.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` | Generate aesthetic |
| `Ctrl / ⌘ + Z` | Undo |
| `Ctrl / ⌘ + Shift + Z` | Redo |
| `Esc` | Close dialog |

Generation and history shortcuts are paused while interacting with form controls or dialogs.

## Project structure

The supplied implementation is self-contained, with HTML, CSS, JavaScript, and an embedded favicon in one file. A minimal repository can be organized as follows:

```text
.
├── index.html     # Complete application
└── README.md      # Project documentation
```

## Deployment

Aesthetic Studio can be hosted on static hosting platforms such as GitHub Pages, Vercel, or Netlify. No server-side configuration is required. Publish the directory containing `index.html`.

## Project goals

- Make discovering cohesive visual styles simple and enjoyable.
- Help users experiment with color and typography in a realistic design context.
- Demonstrate responsive front-end development, interactive UI design, browser state management, and practical accessibility considerations without relying on a framework.

## Notes

- Favorites and preferences are stored in the current browser, not synced to an account.
- Contrast checks help evaluate selected color combinations but do not constitute a complete accessibility audit.
- Google Fonts are provided by their respective creators and distributed under their applicable licenses.

---

*Find your aesthetic. Make it your own.*
