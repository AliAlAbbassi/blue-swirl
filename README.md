# blue-swirl

An animated blue silk background, drawn live by a WebGL2 shader. It's a single HTML file with no dependencies.

![preview](preview.png)

Open `index.html` in a browser.

## Palettes

Press `1`–`4` to switch palettes, or open the page with `?p=azure`, `?p=cobalt`, `?p=periwinkle` or `?p=cyan`.

![palettes](palettes.png)

To add your own palette, put a dark `base` and an `accent` colour in `PALETTES` at the top of the script.

## How it works

The whole effect is one fragment shader that runs on the GPU for every pixel, every frame:

1. **Twirl.** Each pixel is rotated around the centre, and the rotation gets stronger toward the middle.
2. **Domain warp.** Five passes of sine waves push the coordinates around, each at a finer scale. This makes the folds.
3. **Bands.** A few sines of the warped position give each pixel a value, which picks a blend between `base` and `accent`.
4. **Shading.** A second sine darkens parts of the surface, which reads as light and shadow on glossy fabric.
5. **Vignette.** The edges are darkened.

## Settings

| Constant | Default | What it does |
| --- | --- | --- |
| `SPEED` | `0.08` | How fast it moves |
| `RENDER_SCALE` | 75% of screen pixels | Lower is softer and cheaper, higher is sharper |

The page renders a still frame for visitors who have reduced motion turned on. Without WebGL2, it falls back to a CSS gradient.

## Using it as a page background

Copy the `<canvas>`, its CSS and the `<script>` into the page. Set the canvas to `position: absolute` inside the hero section instead of `fixed` if it should only cover the hero.
