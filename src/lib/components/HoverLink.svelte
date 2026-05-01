<script lang="ts">
	/**
	 * A pink text link that, on hover, reveals a thumbnail image/gif
	 * replacing the text. The thumbnail is sized to roughly match the
	 * text's inline dimensions so the paragraph flow doesn't break too much.
	 */

	interface Props {
	href: string;
	label: string;
	thumbnail?: string;
	external?: boolean;
}

let { href, label, thumbnail, external = false }: Props = $props();

	let hovered = $state(false);
	let linkEl: HTMLAnchorElement | undefined = $state();
</script>

<a
bind:this={linkEl}
	{href}
	target={external ? '_blank' : undefined}
	rel={external ? 'noopener noreferrer' : undefined}
	class="hover-link"
	class:has-thumb={!!thumbnail}
	onmouseenter={() => (hovered = true)}
	onmouseleave={() => (hovered = false)}
><span class="label" class:hidden={hovered && !!thumbnail}>{label}</span>{#if thumbnail}<span class="thumb-wrap" class:visible={hovered}><img src={thumbnail} alt="{label} preview" class="thumb" /></span>{/if}</a>

<style>
	.hover-link {
		color: var(--color-pink);
		position: relative;
		display: inline;
		cursor: pointer;
	}

	.label.hidden {
		opacity: 0;
	}

	.thumb-wrap {
		position: absolute;
		left: 50%;
		top: 50%;
		transform: translate(-50%, -50%);
		pointer-events: none;
		opacity: 0;
		z-index: 10;
	}

	.thumb-wrap.visible {
		opacity: 1;
	}

	.thumb {
		display: block;
		height: clamp(80px, 12vw, 180px);
		width: auto;
		border-radius: 0px;
		object-fit: cover;
		filter: saturate(1.1);
	}
</style>
