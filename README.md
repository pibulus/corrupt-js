# corrupt.js

Make text glitch and scramble on hover. Tiny, zero-dependency JavaScript library (~3.9 KB gzipped).

Inspired by [baffle.js](https://github.com/camwiegert/baffle), built for live pointer interaction instead of one-shot reveal animations.

## Quick start
Drop in `lib/corrupt.min.js` directly or via jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/gh/pibulus/corrupt-js@main/lib/corrupt.min.js"></script>

<h1 class="corrupt">HOVER ME</h1>
<span class="corrupt" data-corrupt-style="witchhouse">WITCHHOUSE</span>
```

## Built-in styles
`witchhouse` · `sparkle` · `matrix` · `glitch` · `zalgo` · `melt` · `ascii`

## Deep dive
- Full JavaScript API, custom character sets, flicker/wave modes, and event options live in [`docs/API.md`](./docs/API.md).

## License
[MIT](LICENSE). Built by [Pablo](https://madebypablo.app) in Melbourne and Bangkok.
