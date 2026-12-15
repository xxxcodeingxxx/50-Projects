<p align="center">
  <img src="./assets/images/banner.png" alt="PadStack by John Downs — a stack of colorful Markdown notepads" width="100%">
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white">
  <img alt="CSS" src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&amp;logo=css&amp;logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-FFE459?style=for-the-badge&amp;logo=javascript&amp;logoColor=09132E">
  <a href="https://marked.js.org/"><img alt="Markdown with Marked" src="https://img.shields.io/badge/Markdown-Marked-9CEBC4?style=for-the-badge&amp;logo=markdown&amp;logoColor=white&amp;labelColor=09132E"></a>
</p>

<h1 align="center">📝 PadStack</h1>

<p align="center"><strong>One screen. A pad for every thought.</strong></p>

<p align="center">
  <img alt="In development" src="https://img.shields.io/badge/status-in_development-C6ACFF?style=flat-square">
  <img alt="Browser storage" src="https://img.shields.io/badge/storage-browser-9CEBC4?style=flat-square">
  <a href="./ATTRIBUTION.md"><img alt="Docs and artwork under CC BY 4.0" src="https://img.shields.io/badge/docs_%26_art-CC_BY_4.0-FFE459?style=flat-square"></a>
</p>

Keep a shopping list open beside a project plan and jot down measurements in a third pad. **PadStack** is a browser-based notes app designed to keep all three in view and bring them back after a refresh.

## ✨ On the drawing board

| Feature                | How it works                                                                |
| ---------------------- | --------------------------------------------------------------------------- |
| 🗂️ Multiple notepads   | Keep several notes on screen so you can refer to one while writing another. |
| ✍️ Markdown formatting | Use headings, lists, bold text, and links to organize each pad.             |
| 💾 Saved notes         | Reload the page in the same browser and pick up where you left off.         |

## 🧰 A project in three pads

| 📐 Measurements       | 🛒 Supply run    | 📋 Before leaving |
| --------------------- | ---------------- | ----------------- |
| Vanity — **24 in**    | Two supply lines | Check for leaks   |
| Window — **34 in**    | One mini blind   | Test the blind    |
| Baseboard — **12 ft** | Paintable caulk  | Take final photos |

Here’s how the middle pad looks in Markdown.

```markdown
## 🛒 Supply run

- **Two** supply lines
- One mini blind
- Paintable caulk
```

## ⚙️ Under the hood

HTML gives each pad its structure, CSS lays out the workspace, and JavaScript manages the notes. [Marked](https://marked.js.org/), loaded via [jsDelivr](https://www.jsdelivr.com/package/npm/marked), turns Markdown into HTML for display.

> [!TIP]
> Browser storage keeps notes local to this site and browser profile. Clearing site data can erase them. Keep a separate copy of anything important.

---

<p align="center">
  <strong>Created by John Downs</strong><br>
  <a href="./ATTRIBUTION.md">🎨 Artwork and documentation credits</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
</p>
