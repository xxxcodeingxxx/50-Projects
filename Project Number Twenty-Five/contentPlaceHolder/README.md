![Shimmer Frame — animated content placeholder](./assets/icons/cover.svg)

# ✨ Shimmer Frame

**An animated content placeholder built with HTML, CSS, and JavaScript.** A card takes shape before its content arrives. A ribbon of light sweeps across the empty image and text bars until the real card is ready.

**🧱 HTML** · **🌈 CSS gradients** · **⚡ Vanilla JavaScript**

## 🎬 The reveal

| 🖼️ First paint                                      | ✨ While loading                                                     | 📰 Content ready                                                            |
| --------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Reserve the image area and the headline beneath it. | Move one gradient across the card so the highlights travel together. | Swap in the image and text, stop the animation, and keep the card in place. |

## 🎨 Inside the shimmer

The signature palette moves from iris purple `#624BE2` through lilac `#AE86FF` to lagoon `#4CD3D8`. For a softer sweep, use lilac as a translucent highlight over a quiet base.

```css
.skeleton {
  position: relative;
  overflow: hidden;
  background: #e8e5f1;
}

.skeleton::after {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: linear-gradient(
    105deg,
    transparent 25%,
    #f8f5ffcc 50%,
    transparent 75%
  );
  animation: shimmer 1.6s ease-in-out infinite;
}

@keyframes shimmer {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(100%);
  }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton::after {
    animation: none;
    opacity: 0;
  }
}
```

## 🛠️ Building the card

- **🧱 HTML** — Give the loading shell the same image aspect ratio and text widths as the finished card. Hide decorative bars from screen readers with `aria-hidden="true"`.
- **🎨 CSS** — Apply the shimmer to the placeholder shapes. Keep the reduced-motion rule alongside the animation so the layout works as a still skeleton, too.
- **⚡ JavaScript** — Set `aria-busy="true"` on the content region while loading. When the content is ready, replace the skeleton and clear the busy state. On failure, replace it with a readable error and clear the busy state there as well.

## 📌 Add the matching favicon

Extract the assets beside your project's `index.html`, preserving the `assets/` folder. Paste these links into the document head.

```html
<link
  rel="icon"
  href="./favicon.ico"
  sizes="16x16 32x32 48x48 64x64 128x128 256x256"
/>
<link
  rel="icon"
  type="image/png"
  sizes="32x32"
  href="./assets/favicon-32.png"
/>
<link rel="icon" type="image/svg+xml" sizes="any" href="./assets/favicon.svg" />
```

## 💜 Creative Commons credit

_Shimmer Frame_ artwork and README by **John Downs**, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). For a reusable credit line and adaptation example, see [ATTRIBUTION.md](ATTRIBUTION.md).
