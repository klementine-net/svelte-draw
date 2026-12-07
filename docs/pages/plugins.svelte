<script lang="ts">
	import { dotBoard, plugins } from '../examples/dot/board.ts';
	// The plugin on the page, shown as the very files the page runs.
	import viewCode from '../examples/dot/dot-view.svelte?highlight';
	import utilCode from '../examples/dot/dot.ts?highlight';
	import pluginCode from '../examples/dot/plugin.ts?highlight';
	import LiveCanvas from '../examples/live-canvas.svelte';

	const editor = dotBoard();
</script>

<p>
	Every kind of shape and every tool in Draw is a plugin, also the ones it comes with. A plugin is a
	list of classes for the engine and, for the screen, a view and its tool's entry for a toolbar.
	This page builds one: a voting dot, as used in workshops to pick among ideas. It runs below.
</p>

<div class="not-prose my-8">
	<LiveCanvas
		{editor}
		{plugins}
		label="Ideas to vote on with dots"
		class="h-80 rounded-md bg-(--paper) shadow-[0_0_0_1px_var(--line)]"
	/>
	<p class="mt-3 text-label font-normal text-ink3">
		Pick Vote in the toolbar (or press B) and click a note. Each click is a vote.
	</p>
</div>

<h2>The kind and its tool</h2>
<p>
	A <code>ShapeUtil</code> says what a dot is to the engine: its default props, its box, what counts
	as touching it, and its outline (for hover and selection). It draws nothing. The tool is a
	<code>StateNode</code> with one state that waits for a click; a tool with more to do (a drag, a second
	click) has a state for each step.
</p>
<!-- eslint-disable-next-line svelte/no-at-html-tags -- highlighted at build time from the docs' own file -->
{@html utilCode}
<p>
	Nothing in this file needs Svelte. If it should also run under plain Node, a test without a build
	for one, the file itself has to take these names from
	<code>@klementine/svelte-draw/core</code>: the main import also brings the canvas's components,
	which only a Svelte build can load.
</p>

<h2>The view</h2>
<p>
	A Svelte component draws one shape in its own space; the canvas puts it in place, turns it and
	cuts it off at a frame's edge. <code>--kd-color</code> is the shape's colour from its style.
</p>
<!-- eslint-disable-next-line svelte/no-at-html-tags -- highlighted at build time from the docs' own file -->
{@html viewCode}

<h2>The plugin</h2>
<p>
	The plugin puts them together: the kind, the tool, the key that picks it, the view and the
	toolbar's entry. Give it to the editor and the canvas with the others; a toolbar reads its entry.
</p>
<!-- eslint-disable-next-line svelte/no-at-html-tags -- highlighted at build time from the docs' own file -->
{@html pluginCode}
<pre class="code"><code
		>{`const plugins = [...defaultPlugins, dotPlugin];
const editor = new Editor({ plugins });`}</code
	></pre>
<p>
	A plugin can also bring buttons that do something at once instead of picking a tool:
	<code>actions</code>, each with an <code>id</code>, a <code>label</code>, an <code>icon</code>
	and what it does (<code>run(editor)</code>). The built-in image plugin has one, Image, which opens
	the file picker; a toolbar reads them beside the tools.
</p>
<pre class="code"><code
		>{`actions: [{ id: 'image', label: 'Image', icon: ImageSquare, run: (editor) => pickFiles(editor) }]`}</code
	></pre>

<h2>More a kind can say</h2>
<p>
	A <code>ShapeUtil</code> has more hooks, each with a default that does nothing: whether a shape
	holds text (<code>canEdit</code>), which styles it shows, handles of its own (a line's ends),
	where an arrow attached to it stops (<code>edgePoint</code>), whether it is made from pasted text
	or a dropped file (<code>fromText</code>, <code>fromFile</code>), switches in the right-click menu
	(<code>toggles</code>). The
	<a href="../reference/#shape-util">API reference</a> lists them all.
</p>
