<script lang="ts">
	import HoverLink from "$lib/components/HoverLink.svelte";

	/*
	 * To add thumbnail images/gifs, place them in /static/assets/ and pass
	 * the path as the `thumbnail` prop. For example:
	 *   thumbnail="/assets/draws-thumb.gif"
	 *
	 * The images below are left undefined so the site works without assets.
	 * Replace the `undefined` values with your actual asset paths.
	 */

	const thumbnails: Record<string, string | undefined> = {
		draws: "./assets/draw.jpg", // e.g. "/assets/draws.gif"
		animates: "./assets/animates.gif", // e.g. "/assets/animates.gif"
		writing: undefined, // e.g. "/assets/writing.gif"
		fungi: "./assets/fungi.jpg", // e.g. "/assets/fungi.gif"
		graphics: "./assets/graphics.gif", // e.g. "/assets/graphics.gif"
		sengkang: "./assets/sengkang.png", // e.g. "/assets/sengkang.gif"
		otherPeople: "./assets/other-peoples-books.png", // e.g. "/assets/other-peoples-books.gif"
	};
</script>

<svelte:head>
	<title>Kimberly Wee</title>
</svelte:head>

<div class="page">
	<main class="hero">
		<p class="bio">
	This site belongs to <strong class="name">Kimberly Wee</strong>. She is an interdisciplinary
	designer based in Singapore. She <HoverLink href="/draws" label="draws" thumbnail={thumbnails.draws} />, <HoverLink href="/animates" label="animates" thumbnail={thumbnails.animates} />, and enjoys
	<HoverLink href="/writing" label="writing" thumbnail={thumbnails.writing} /> about events that are happy, sad, and devastatingly
	honest. Of all her past experiences, she is the most fond of her
	time volunteering at the Singapore Herbarium as a <HoverLink href="/fungi" label="fungi research assistant" thumbnail={thumbnails.fungi} /> where she conducted microscopy to identify
	and catalog native fungi species. She is currently a <HoverLink href="https://www.straitstimes.com/multimedia/graphics/2025/06/why-handwriting-matters/index.html" label="graphics journalist" thumbnail={thumbnails.graphics} external />.
	She edits Science Fiction stories for the <HoverLink href="https://sengkangsfj.cargo.site/" label="Sengkang Sci-fi Journal" thumbnail={thumbnails.sengkang} external/>, and runs
	<HoverLink href="https://otherpeoplesbooks.cargo.site/" label="Other People's Books" thumbnail={thumbnails.otherPeople} external />, a micro-press for
	handmade books.
</p>
	</main>
</div>

<style>
	.page {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		padding: var(--page-padding-y) var(--page-padding-x);
	}

	/* ── Hero bio ── */
	.hero {
		flex: 1;
		display: flex;
		align-items: flex-start;
	}

	.bio {
		font-size: 2rem;
		line-height: 1;
		font-weight: 500;
		max-width: 760px;
		color: var(--color-body);
		letter-spacing: 0.05rem;
	}

	.name {
		color: var(--color-bold);
		font-weight: 500;
	}

	/* ── Responsive ── */
	@media (max-width: 640px) {
		.page {
			padding: 1.25rem;
		}

		.bio {
			font-size: 1.6rem;
			font-weight: 400;
		}

		.top-nav {
			font-size: 1.1rem;
			margin-bottom: 2.5rem;
		}
	}
</style>
