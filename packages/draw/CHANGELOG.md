# Changelog

## 0.1.2 (2026-12-06)

- **Pictures work in a built app.** `toSvg` and `toPng` failed where a font of the canvas is
  named in double quotes, which is what a build's CSS minifier writes. Font files are now asked
  for where their style sheet says they are, not from the page's address, so a picture carries
  the fonts it is drawn with.
- **An asset store can keep names instead of links.** `AssetStore.resolve` says what an image is
  shown from, so a document can hold your app's own name for a file. `upload` may answer
  undefined for a file that was not stored: nothing is added then.
- **An image keeps its proportions** when it is resized. An image whose file does not load shows
  its empty place instead of the browser's broken picture.
- **Images that are kept elsewhere are in the picture.** With an asset store that answers links,
  `toSvg` and `toPng` left the images out; now their files go into the picture.

## 0.1.1 (2026-11-26)

- **A new home, no change to the code.** The repository is
  `github.com/klementine-net/svelte-draw` and the documentation is at
  `docs.klementine.net/svelte-draw`. The old addresses forward. This version only corrects the
  links the package carries.

## 0.1.0 (2026-11-26)

The first version on npm: `npm install @klementine/svelte-draw`. The entries below are what
changed on the way to it.

- **The project is svelte-draw**, published as `@klementine/svelte-draw`.
- **Breaking: one import.** `@klementine/svelte-draw` is the Svelte layer with the whole engine
  in it: `Canvas`, the built-in plugins with their views, `Editor` and the rest. The engine
  alone, for where there is no Svelte, is `@klementine/svelte-draw/core`. The `/svelte` entry is
  gone.
- **Breaking: no controls in the library.** `Draw`, `DrawToolbar`, `StylePanel`, `StyleRow`,
  `ZoomControl`, `PageMenu`, `CanvasMenu` and `defaultLabels` moved to the whiteboard example
  (`examples/whiteboard/src/lib/ui`), to copy. The library needs no design system and no
  Tailwind.
- **Breaking: the canvas's look is its own.** `draw.css` is plain CSS on `--kd-ground`,
  `--kd-ink`, `--kd-line`, `--kd-layer`, `--kd-select` and `--kd-font-sans`, with defaults.
- `Canvas` takes `around`, for what goes around its surface (a context menu's trigger), and
  no longer takes `labels`. `Minimap` takes a `label`.

- **Built like a Svelte library.** The package is `dist`: JavaScript, `.svelte` files and
  types, made by svelte-package and checked by publint.
- **Breaking: `editText` is an attachment.**
  `use:editText={{ editor, text, onchange }}` becomes
  `{@attach editText({ editor, text: () => text, onchange })}`. `text` is a function now: it is
  read once, as the edit starts, so typing never runs the attachment again.
- A group in the toolbar shows a tool picked from it by key in the same frame.
- The canvas, the note and the text shape do their DOM work in attachments, not effects.
- Browser tests for the Svelte layer: `pnpm test:browser`.
