# svelte-draw

An infinite canvas for Svelte: draw, write, drag out shapes, connect them with arrows, add
pictures and links, group, frame, turn, snap, copy and paste, undo, on several pages. It keeps
the document in the browser, shows the same board in every open tab and saves pictures and files.
Shapes and tools are plugins, so the same engine can be a whiteboard today and a design tool later.

![The svelte-draw demo: a hand-drawn rectangle with an arrow to a blue circle, sticky notes in four colours, a star, a cloud and a picture of hills, with the page menu, the style panel, the toolbar and a small map around them](docs/static/board.png)

> [!WARNING]
> **Early development.** Draw works, and it is young. Its API will change between releases
> without notice, and parts of it are little tested. Pin the version you install, and check
> [what is built](FEATURES.md) before you rely on a part of it.

**Documentation:** <https://docs.klementine.net/svelte-draw/>, with a board to draw on and
examples that run. **Demo:** <https://docs.klementine.net/svelte-draw/demo/>. Both keep what
you draw in your own browser: no drawing is sent anywhere. The two sites count visits with
Cloudflare Web Analytics, without cookies.

## Install

```sh
npm install @klementine/svelte-draw
```

```svelte
<script lang="ts">
	import { Canvas, defaultPlugins, Editor } from '@klementine/svelte-draw';
	import '@klementine/svelte-draw/draw.css';

	const editor = new Editor({ plugins: defaultPlugins });
</script>

<div style="height: 100dvh">
	<Canvas {editor} plugins={defaultPlugins} label="Whiteboard" />
</div>
```

That is a whiteboard, worked by its keys (`D` draws, `R` a rectangle, `T` text, `N` a note). `@klementine` is
the author's organization on npm.
svelte-draw needs Svelte 5.57 or newer and nothing else: the styles are plain CSS. The engine
alone, for a server or a script without Svelte, is `@klementine/svelte-draw/core`: plain
TypeScript that Node runs as it is.

The library provides the canvas and the logic; the toolbar, the panels and the menus you build in
your own design. Build them on the editor, or adapt the set in [the whiteboard example](examples/whiteboard/src/lib/ui), which is what the
demo shows: Svelte components on [bits-ui](https://bits-ui.com) and one plain stylesheet. [Getting started](https://docs.klementine.net/svelte-draw/docs/start/) has the
rest, and [FEATURES.md](FEATURES.md) lists what is built and what is not.

## Built with AI

Draw's code, tests and documentation are written by AI coding agents (Claude Code), directed
by the project's maintainers. How each part was checked, by which tests or by trying it in a
browser, is listed at the end of [FEATURES.md](FEATURES.md).

## This repository

| Folder                | What                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------ |
| `packages/draw`       | the library, `@klementine/svelte-draw`: the engine and its Svelte layer. Start there |
| `examples/whiteboard` | the demo: a whiteboard kept in the browser, with a full set of controls to copy      |
| `docs`                | the documentation: its pages and live canvases, shown at docs.klementine.net         |

How it is built, how to write a plugin and the collaboration seam: `packages/draw/README.md`.

## Develop

Node 24 and pnpm 11. Everything in this repository installs from npm.

```sh
pnpm install
pnpm dev      # the demo, on http://localhost:5196
pnpm check && pnpm test && pnpm lint
pnpm test:browser  # the canvas and the controls, in the Chrome installed on the machine
```

The demo uses the library as it ships: built, in `packages/draw/dist`. `pnpm dev`, `check` and
`lint` build it first, and `pnpm dev` rebuilds it on every change.

The documentation is the folder `docs/`: its pages, the examples that run in them and a
manifest, by the standard of [docs.klementine.net](https://docs.klementine.net). That site
builds and shows them, with the demo, from the package as it is on npm.

## Credits

Draw's architecture is inspired by [tldraw](https://tldraw.dev): records in a reactive store,
one class per kind of shape, tools as state machines. Draw is an independent project, written
from scratch for Svelte; it contains no tldraw code and is not affiliated with tldraw Inc.

Ink strokes are drawn with [perfect-freehand](https://github.com/steveruizok/perfect-freehand),
the stacking order comes from
[fractional-indexing](https://github.com/rocicorp/fractional-indexing), and the icons are
[Phosphor](https://phosphoricons.com).

## Licence

[MIT](LICENSE). Use it, change it, ship it; keep the copyright notice.
