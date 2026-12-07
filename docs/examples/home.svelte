<script lang="ts">
	import { homeBoard, phoneTools, plugins } from './home-board.ts';
	import LiveCanvas from './live-canvas.svelte';

	/*
	 * The board on the home page: a few things a person would put on a whiteboard, to draw on.
	 * A phone's toolbar shows fewer tools; the demo has the rest.
	 */
	const editor = homeBoard();
</script>

<LiveCanvas
	{editor}
	{plugins}
	tools={phoneTools}
	label="A whiteboard to try Draw on"
	class="h-[26rem] md:h-[32rem]"
/>
