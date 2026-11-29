<p align="center"><img src="./assets/kinetic-banner.svg" width="100%" alt="Kinetic Loading — three frames of a two-blade pinwheel in motion"></p>

<h1 align="center">⚡ Kinetic Loading ⚡</h1>
<p align="center"><strong>A little choreography for the space between a click and a result.</strong></p>
<p align="center">🧱 HTML &nbsp;·&nbsp; 🎨 CSS &nbsp;·&nbsp; ⚙️ JavaScript</p>

## 🌀 The idea

A loading indicator has one job to do while the rest of the page catches up. This project explores how much you can say with a repeating shape, a change of angle, and a well-timed pause. The teal and coral blades in the project artwork share a pivot. Follow the coral tip across the banner to see how a single shape can suggest a whole turn.

## 🎛️ At the workbench

| Dial | Try it | Watch for |
| --- | --- | --- |
| ⏱️ Duration | Double the length of one cycle. | Can you trace one blade through the turn? |
| 🧲 Pivot | Move the transform origin toward one tip. | The same rotation starts to look like an orbit. |
| 🎢 Easing | Compare linear motion with ease-in-out. | One keeps a steady pace. The other lingers at each end. |

## 🚀 Run it locally

From the folder containing your project's `index.html`, start a local server with `python -m http.server 8000`. Open **http://localhost:8000** in your browser. If you use VS Code with Live Server, right-click `index.html` and choose **Open with Live Server**.

## 📐 Make the wait readable

- 💬 Pair the graphic with a short status like “Loading preview…”. Give that text a `role="status"` container so assistive technology can announce changes.
- 🌙 For reduced motion, keep a still frame and the status text visible.
- ✅ When the work finishes, replace the loading message with the result. Tie that change to the operation completing so a slow request gets an honest signal.

## 🎨 Add the tab icon

Keep `favicon.ico` beside your `index.html` and copy the supplied `assets` folder alongside it. Paste these lines inside `<head>`.

```html
<link rel="icon" href="./favicon.ico" sizes="16x16 32x32 48x48">
<link rel="icon" type="image/svg+xml" href="./assets/icons/favicon.svg" sizes="any">
<link rel="apple-touch-icon" sizes="180x180" href="./assets/icons/apple-touch-icon.png">
```

The editable SVG and transparent PNG exports live in [assets/icons](./assets/icons/). The project mark uses **lagoon teal** `#099E94` and **flare coral** `#FF634D`.

## ✍️ Credits & reuse

**John Downs** · Kinetic Loading  
The README and project artwork are available under **Creative Commons Attribution 4.0 International**. Get the [copy-ready attribution](./ATTRIBUTION.md) or [read the license](https://creativecommons.org/licenses/by/4.0/).
