<script lang="ts">
	import { Api } from '#docs';
	// Read from the library's source when the site is built (the manifest's `api`).
	import api from '#api';
</script>

<p>
	Read from the library's source when this site was built, so it says what the code says. Every
	method is called on the editor (<code>editor.select(ids)</code>); a method's arguments that name
	shapes take their ids.
</p>

<h2 id="editor">Editor</h2>
<p>
	<code>new Editor(&#123; plugins, store?, initialTool?, assets? &#125;)</code>. The editor owns the
	document (its store and history), the view (camera, selection) and the tools. Its values are
	signals: <code>.get()</code> reads and is reactive in Svelte, <code>.peek()</code> reads without
	tracking, <code>.set()</code> writes.
</p>
<Api of={api.Editor} />

<h2 id="shape-util">ShapeUtil</h2>
<p>
	The base class of a kind of shape. <code>defaultProps</code>, <code>bounds</code> and
	<code>resize</code> are required; every other hook has a default.
</p>
<Api of={api.ShapeUtil} />

<h2 id="state-node">StateNode</h2>
<p>
	The base class of a tool and of each of its states. A state handles only the events it has a
	method for; the rest walk on down the active path.
</p>
<Api of={api.StateNode} />

<h2 id="components">Components</h2>
<p>
	From <code>@klementine/svelte-draw</code>, like the classes above. The classes also come from
	<code>@klementine/svelte-draw/core</code>, the engine alone; the components do not.
</p>
<Api of={api.components} />
