<p align="center"><img src="./assets/imgs/banner.png" alt="Heartframe — Double click to heart" width="100%"></p>

# Heartframe

Double-click a mountain print and a pixel heart rises from the exact spot you clicked. Each gesture adds one heart to _Afterglow_, an original landscape of layered plum ridges under a peach sky.

**[Run it locally](#run-it-locally)** · **[Inside the interaction](#inside-the-interaction)** · **[Artwork & attribution](#artwork--attribution)**

## Run it locally

Download the project, extract the ZIP, and open **index.html**. Double-click anywhere on the print. On a phone, tap **♥ Heart**. With a keyboard, tab to **Heart** and press **Enter** or **Space**.

For a stable local address, run the following from the project directory and open [localhost:8000](http://localhost:8000).

```sh
python -m http.server 8000
```

## Inside the interaction

| Input                                 | What happens                                            |
| ------------------------------------- | ------------------------------------------------------- |
| Single click on the print             | Leaves the count alone.                                 |
| Double-click on the print             | Adds one heart and places the animation at the pointer. |
| Activate the Heart button             | Adds one heart at the center of the print.              |
| Return to the same browser and origin | Restores the count when browser storage is available.   |

The browser’s native `dblclick` event supplies the pointer coordinates. JavaScript converts them to percentages of the print and dispatches a bubbling custom event named **`imageheart`**. The button dispatches the same event with both coordinates set to 50. One listener updates the count and draws the heart, so both inputs behave consistently.

```js
// Observe hearts anywhere above the print in the DOM.
document.addEventListener('imageheart', ({ detail }) => {
  console.log(`Heart at ${detail.x}%, ${detail.y}%`);
});
```

The counter belongs to this browser and image. Every gesture counts, including repeat hearts. A shared total across visitors would require server-side storage. If storage is blocked, the counter lasts for the current visit. Reduced-motion mode shows a stationary heart.

## Make it yours

| File          | What to change                                                                   |
| ------------- | -------------------------------------------------------------------------------- |
| `index.html`  | Replace the print, title and descriptive alt text.                               |
| `style.css`   | Adjust the frame, paper color, typography and button.                            |
| `script.js`   | Tune the animation or change the storage key when you feature another image.     |
| `assets/`     | Find the banner, landscape and transparent heart icons in 16, 32, 48 and 180 px. |
| `favicon.ico` | Multi-resolution browser icon with 16, 32 and 48 px variants.                    |

## Artwork & attribution

**Heartframe** by **John Downs**. The artwork and README are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). For the full asset list and a credit you can paste into your own project, see [ATTRIBUTION.md](ATTRIBUTION.md).
