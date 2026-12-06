<script lang="ts">
	import type { ImageShape } from '../core.ts';
	import type { ShapeViewProps } from './plugin.ts';

	/** ImageView: a picture, from the asset record the shape points at. */
	let { shape, editor }: ShapeViewProps<ImageShape> = $props();

	const asset = $derived.by(() => {
		const record = editor.store.get(shape.props.assetId);
		return record?.type === 'asset' ? record : undefined;
	});
	const src = $derived(
		asset && (editor.assets.resolve ? editor.assets.resolve(asset.src) : asset.src)
	);
	/** The address that did not answer with a picture. */
	let failed = $state<string>();
</script>

{#if asset && src && src !== failed}
	<img
		class="kd-image"
		{src}
		alt={asset.name}
		width={shape.props.w}
		height={shape.props.h}
		draggable="false"
		onerror={() => (failed = src)}
	/>
{:else}
	<!-- The file has not arrived (yet), or is not there any more: its place is kept. -->
	<div
		class="kd-image kd-image-missing"
		role="img"
		aria-label={asset?.name}
		style:width="{shape.props.w}px"
		style:height="{shape.props.h}px"
	></div>
{/if}
