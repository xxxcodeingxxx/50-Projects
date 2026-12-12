<p align="center">
  <img src="./assets/images/banner.png" width="100%" alt="KeyVolt — Password Generator">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-00e5d6?style=for-the-badge&labelColor=062633" alt="In development">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<h1 align="center">⚡ KeyVolt</h1>
<p align="center"><strong>Pick the rules. Generate a password. Copy it in one click.</strong></p>
<p align="center">
  <a href="#roadmap">🎛️ Controls</a> &nbsp; • &nbsp;
  <a href="#example">🎲 Example</a> &nbsp; • &nbsp;
  <a href="#build">🛠️ Build notes</a> &nbsp; • &nbsp;
  <a href="#credit">🎨 Credits</a>
</p>

## 🔐 Why KeyVolt?

One site insists on a symbol. The next one rejects half the symbols on your keyboard. I’m building **KeyVolt** so you can set the rules once and generate a fresh password without hand-editing the result.

<a id="roadmap"></a>

## 🎛️ Planned controls

| Control         | What it will do                                            |
| :-------------- | :--------------------------------------------------------- |
| 📏 **Length**   | Set the exact number of characters.                        |
| 🔤 **Letters**  | Toggle uppercase and lowercase independently.              |
| 🔢 **Digits**   | Include numbers from `0` through `9`.                      |
| ✨ **Symbols**  | Pick the punctuation the site accepts.                     |
| 🎲 **Generate** | Get a new result while keeping the same settings.          |
| 📋 **Copy**     | Copy the result and confirm when it reaches the clipboard. |

<a id="example"></a>

## 🎲 Same rules, different results

Imagine a site that accepts 16 characters and allows only `!` and `#` as symbols. With both letter cases and digits enabled, two clicks could look like this.

| Click             | Illustrative output |
| :---------------- | :------------------ |
| ⚡ Generate       | `v8!Qp2#Lw7Rt4Xk9`  |
| 🔄 Generate again | `K4zm!8Sr#6Ua9pW2`  |

> [!NOTE]
> These examples are public. Never use them as passwords.

<a id="build"></a>

## 🛠️ Build notes

I’m using **HTML** for the form, **CSS** for the responsive layout, and **vanilla JavaScript** for generation and clipboard controls.

### 🧪 Before the first release

- [ ] Generate passwords locally with the [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues).
- [ ] Keep generated passwords out of logs and browser storage.
- [ ] Include at least one character from each selected group.
- [ ] Explain what to change if the length is too short or all groups are off.
- [ ] Make every control usable by keyboard and announce copy feedback to screen readers.

<details>
<summary><strong>🧩 Favicon setup</strong></summary>

With `index.html` beside the `assets` folder, add these lines inside `<head>`.

```html
<link rel="icon" href="./assets/icons/favicon.ico" sizes="16x16 32x32 48x48" />
<link
  rel="icon"
  type="image/png"
  sizes="16x16"
  href="./assets/icons/favicon-16x16.png"
/>
<link
  rel="icon"
  type="image/png"
  sizes="32x32"
  href="./assets/icons/favicon-32x32.png"
/>
<link
  rel="icon"
  type="image/svg+xml"
  sizes="any"
  href="./assets/icons/favicon.svg"
/>
<link
  rel="apple-touch-icon"
  sizes="180x180"
  href="./assets/icons/apple-touch-icon.png"
/>
```

The 192×192 and 512×512 PNGs are available for a future web app manifest.

</details>

<a id="credit"></a>

## 🎨 Credits & attribution

**KeyVolt** is a project by **John Downs**. The README, banner, and favicon artwork are available under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

[📄 Copy the attribution](ATTRIBUTION.md) · [📜 License scope](LICENSE.md)

---

<p align="center">
  <img src="assets/icons/favicon.svg" width="36" alt=""><br>
  <strong>John Downs</strong> · Columbus, Ohio<br>
  <sub>⚡ KeyVolt &nbsp; • &nbsp; HTML, CSS &amp; JavaScript</sub>
</p>
