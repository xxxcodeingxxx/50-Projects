<p align="center"><img src="assets/icons/toast-banner.svg" width="100%" alt="Toast Notifications by John Downs, illustrated with a stack of status messages"></p>

# 🍞 Toast Notifications

A small HTML, CSS, and JavaScript project exploring a familiar moment on the web. You click **Copy link**, a little “Link copied” message pops up, and you keep right on working. That little message is a _toast_.

<p align="center">
<img alt="Markup · HTML5" src="https://img.shields.io/badge/Markup-HTML5-c34d2b?style=for-the-badge">
<img alt="Style · CSS" src="https://img.shields.io/badge/Style-CSS-62458d?style=for-the-badge">
<img alt="Logic · JavaScript" src="https://img.shields.io/badge/Logic-JavaScript-917018?style=for-the-badge">
<img alt="UI · Toast" src="https://img.shields.io/badge/UI-Toast-443650?style=for-the-badge">
<img alt="Docs · Markdown" src="https://img.shields.io/badge/Docs-Markdown-4b5775?style=for-the-badge">
<img alt="Icons · SVG + PNG + ICO" src="https://img.shields.io/badge/Icons-SVG%20%2B%20PNG%20%2B%20ICO-366951?style=for-the-badge">
<img alt="Artwork · CC BY 4.0" src="https://img.shields.io/badge/Artwork-CC%20BY%204.0-635083?style=for-the-badge">
</p>

## 💬 What makes a good toast?

Give each message one job. These are examples of the copy behind the banner and how it could work in the interface.

| Trigger                         | Toast copy                    | Timing                                                   |
| ------------------------------- | ----------------------------- | -------------------------------------------------------- |
| 📤 Someone selects a photo      | **Uploading photo…**          | Show while the upload is in progress.                    |
| 🔗 The clipboard write succeeds | **Link copied.**              | Confirm briefly after the copy finishes.                 |
| ✅ A draft finishes saving      | **Changes saved.**            | Show once the save succeeds.                             |
| ⚠️ A save fails                 | **Couldn’t save. Try again.** | Keep the message available while the user can act on it. |

## 🧰 Under the hood

- **HTML** gives the trigger a real button and the message a place on the page.
- **CSS** handles the card shape, spacing, and entrance. A reduced-motion style can skip the slide.
- **JavaScript** listens for the result of an action, picks the message, and controls its lifetime.

> 💡 A quiet success message should leave keyboard focus where the user put it. An existing `role="status"` region can announce the update when its text changes.

## 🎨 The visual kit

The banner pairs warm ivory cards with plum shadows. The tab icon turns the same stack into a single green check. All artwork lives in this repository.

| Swatch        | Color     | Role                     |
| ------------- | --------- | ------------------------ |
| 🍇 Deep plum  | `#241E30` | Background and icon face |
| 🥛 Warm ivory | `#FFF8ED` | Cards and headline       |
| 🍏 Soft lime  | `#B6F593` | Success check            |
| 🪻 Lavender   | `#C8B7FF` | Clipboard feedback       |
| 🍊 Apricot    | `#FFB567` | In-progress feedback     |

## 🔖 Add the favicon

With `index.html` at the project root, paste these tags inside its `<head>`. The ICO includes 16, 32, and 48 pixel versions.

```html
<link rel="icon" href="./favicon.ico" sizes="16x16 32x32 48x48" />
<link
  rel="icon"
  type="image/png"
  sizes="32x32"
  href="./assets/favicon-32.png"
/>
<link rel="icon" type="image/svg+xml" sizes="any" href="./assets/favicon.svg" />
<link
  rel="apple-touch-icon"
  sizes="180x180"
  href="./assets/apple-touch-icon.png"
/>
```

## 🤝 Creative Commons attribution

**Toast Notifications — README, banner, and favicon artwork** © 2026 John Downs. Licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). See [the attribution file](ATTRIBUTION.md) for a reusable credit.
