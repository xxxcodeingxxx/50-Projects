# ↕️ Vertical Slider

![Vertical Slider by John Downs. Lime arrows climb the left track while coral arrows descend the right.](./assets/icons/vertical-slider-banner.svg)

**One side rises as the other falls.** Vertical Slider is a split-screen experiment built with **HTML, CSS, and JavaScript**. Move forward and the two panels trade places with the next pair. Move back and both tracks retrace their steps. 🔄

## 🎞️ The motion

Picture three slide pairs. Start on the middle pair, then move forward once.

| Track       | ⏩ Forward to pair 3 | ⏪ Back to pair 2 |
| :---------- | :------------------- | :---------------- |
| Left panel  | Slides up ↑          | Slides down ↓     |
| Right panel | Slides down ↓        | Slides up ↑       |

The trick is in the pairing. Each panel travels the same distance in the same amount of time, so the next two halves arrive together.

## 🧰 Under the hood

- 🧱 **HTML** gives each track its own column of panels.
- 🎨 **CSS** frames the two tracks in one viewport and handles the vertical transitions.
- ⚡ **JavaScript** keeps track of the active pair and moves both columns on each slide change.

## 🚀 Run locally

Open the project’s `index.html` in your browser. If you’re working in VS Code with Live Server, right-click `index.html` and choose **Open with Live Server** to see changes as you edit.

## 🎨 Project artwork

The lime **↑** and coral **↓** from the banner double as the browser-tab icon. To use the matching favicons, add these lines inside the `<head>` of your root `index.html`.

```html
<link rel="icon" href="./favicon.ico" sizes="16x16 32x32 48x48" />
<link
  rel="icon"
  href="./assets/favicons/favicon.svg"
  type="image/svg+xml"
  sizes="any"
/>
```

## 🤝 Creative Commons attribution

**Vertical Slider** README, banner, and favicon artwork © 2026 John Downs. Licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). See [ATTRIBUTION.md](ATTRIBUTION.md) for a copy-ready credit.
