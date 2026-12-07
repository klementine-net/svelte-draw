<script>
	import { Notice } from '#docs';
</script>

## Start

Install it, make an editor and show it on a canvas: that is already a whiteboard, used with the
keyboard. The toolbar and the panels are yours to build, or to copy from the example.

```sh
npm install @klementine/svelte-draw
```

[Getting started](docs/start/)

```svelte
<script lang="ts">
	import { Canvas, defaultPlugins, Editor } from '@klementine/svelte-draw';
	import '@klementine/svelte-draw/draw.css';

	const editor = new Editor({ plugins: defaultPlugins });
</script>

<Canvas {editor} plugins={defaultPlugins} label="Whiteboard" />
```

## How it is built

Everything on the board is a plain record in one store, and every change is a diff. Undo,
saving and sharing are listeners on that stream. A kind of shape is one class, a tool is a
small state machine, and both come in as plugins. It is structured like the TanStack libraries:
the engine is plain TypeScript and knows no framework, so it runs in a test or on a server just
the same, and Svelte is a layer on top.

[How it is built](docs/concepts/)

## Where it stands

<Notice />

- Written with Claude: the code, the tests and these pages. The pages are not finished, and
  not all of them are reviewed yet.
- It provides the canvas and the logic. You build the toolbar and the menus in your own design,
  or adapt the demo's.
- A board open in two tabs updates in both. Working together over a server is not built yet.
- MIT licensed.

[What is built](docs/features/)
