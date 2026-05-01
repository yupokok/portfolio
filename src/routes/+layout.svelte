<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<meta name="description" content="Kimberly Wee — interdisciplinary designer based in Singapore" />
</svelte:head>

{@render children()}
