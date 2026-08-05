# Disc Bag Visualizer

A disc golf bag visualizer: a coverage heat map, a flight-path chart, a mold library of
~1,200 discs, and gap-based recommendations for what your bag is missing.

**One self-contained HTML file.** No build step, no server, no runtime network calls.
Open it and it works.

## Use it

Open `[dic-bag-visualizer.html](https://nathan-tagg.github.io/disc-bag-visualizer/disc-bag-visualizer.html)` in a browser. That's it.

Your bags live in the browser's `localStorage`, on your device — nothing is uploaded
anywhere. Import and export are manual, via JSON or a QR code.

### A note on the camera

Scanning a bag QR with the live camera needs the page to be served from a real web
address (`https://…` or `http://localhost`). Browsers do not grant camera access to a
file opened straight from disk or from an email attachment, and permissions granted to
such a page cannot be remembered. Loading a photo of a code works everywhere.

## Third-party code

This file bundles two libraries inline, each under its own license. Their license text
is preserved in the source alongside the code it covers.

| Library | License | Purpose |
| --- | --- | --- |
| [jsQR](https://github.com/cozmo/jsQR) 1.4.0 | Apache-2.0 | reading QR codes from the camera and from images |
| [SortableJS](https://github.com/SortableJS/Sortable) | MIT | drag-to-reorder in the bag list |

jsQR is minified from the published `dist/jsQR.js` with esbuild; it is otherwise
unmodified. Neither library is altered in any functional way.

## Disc data

The mold library holds manufacturers' published flight specifications — speed, glide,
turn, fade — compiled from public sources, along with shape and handling notes. These
are factual specifications about physical products, not original expression. Disc and
brand names are trademarks of their respective manufacturers; their use here is
descriptive, to identify the discs the numbers belong to.

Flight numbers vary between plastics, runs and production years. Treat them as a guide.

## License

[MIT](LICENSE) for the code in this repository. The bundled libraries above keep their
own licenses.
