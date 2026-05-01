<script lang="ts">
	import Nav from '$lib/components/Nav.svelte';

	interface Props {
		title: string;
		children: import('svelte').Snippet;
	}

	let { title, children }: Props = $props();
</script>

<svelte:head>
	<title>{title} — Kimberly Wee</title>
</svelte:head>

<div class="section-page">
	<Nav />
	<main class="content">
		{@render children()}
	</main>
</div>

<style>
	.section-page {
		min-height: 100vh;
	}

	.content {
		padding: 0 var(--page-padding-x) var(--page-padding-y);
		max-width: 960px;
	}
</style>
