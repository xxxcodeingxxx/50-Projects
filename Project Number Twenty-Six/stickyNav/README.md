![Sticky Nav — a pinned navigation bar above a scrolling page](./assets/icons/cover.svg)

# 📌 Sticky Nav

Scroll down a long page and the navigation stays within reach. Choose a section and its heading settles just below the bar. This HTML, CSS, and vanilla JavaScript project explores how those two small details work together.

**🧱 HTML landmarks　·　🎨 CSS sticky positioning　·　⚡ Vanilla JavaScript**

## 🧭 Follow the scroll

| When you…                               | What happens                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| Open the page                           | The nav sits in the normal page layout, with space reserved for it.          |
| Scroll past the nav’s starting position | The bar holds at the top while the sections move beneath it.                 |
| Jump to a section                       | The heading lands below the bar, even when the links wrap onto another line. |

## 🛠️ Build the interaction

### 🧱 Give each link a destination

Place the nav beside the main content inside the page body. A short wrapper around just the nav can end its sticky travel early.

```html
<nav class="site-nav" aria-label="Page sections">
  <a href="#overview">Overview</a>
  <a href="#gallery">Gallery</a>
  <a href="#credits">Credits</a>
</nav>

<main>
  <section id="overview"><h2>Overview</h2></section>
  <section id="gallery"><h2>Gallery</h2></section>
  <section id="credits"><h2>Credits</h2></section>
</main>
```

### 🎨 Pin the bar and leave room for the heading

```css
html {
  scroll-padding-top: calc(var(--nav-height, 4rem) + 0.75rem);
}

.site-nav {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1.25rem;
  padding: 1rem;
  background: #122c37;
}

.site-nav a {
  color: #fff6e4;
}
.site-nav a:hover {
  color: #71e6d1;
}
.site-nav a:focus-visible {
  outline: 3px solid #ffc65b;
  outline-offset: 4px;
}
```

### ⚡ Measure the bar when its height changes

Load this script with `defer` or place it after the nav. When the links wrap, the observer updates the space reserved above each destination.

```js
const nav = document.querySelector('.site-nav');

function updateNavHeight() {
  const height = Math.ceil(nav.getBoundingClientRect().height);
  document.documentElement.style.setProperty('--nav-height', height + 'px');
}

updateNavHeight();
const observer = new ResizeObserver(updateNavHeight);
observer.observe(nav);
```

## 🔎 Take it for a scroll

Add enough content to scroll through all three sections. Narrow the window until the links wrap, then use **Tab** and **Enter** to jump to Gallery. The focus outline should be easy to see, and the heading should clear the entire bar. If the bar scrolls away, check which ancestor controls scrolling and how far its container extends.

## 🎯 Install the favicon

Keep `favicon.ico` and the `assets/` folder beside your `index.html`. Place these tags inside `<head>`.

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

## 💛 Credit

_Sticky Nav_ README and artwork by **John Downs**, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Copy the attribution](ATTRIBUTION.md).
