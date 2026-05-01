<script lang="ts">
	import SectionLayout from '$lib/components/SectionLayout.svelte';
</script>

<SectionLayout title="Fungi Research">
	<h1 class="section-title">Fungi Research</h1>
	<p class="section-placeholder">Content coming soon.</p>
</SectionLayout>

<style>
	.section-title {
		font-size: clamp(2rem, 5vw, 4rem);
		font-weight: 500;
		color: var(--color-bold);
		margin-bottom: 1.5rem;
		letter-spacing: -0.02em;
	}

	.section-placeholder {
		font-size: 1.125rem;
		color: var(--color-body);
		font-weight: 300;
	}
</style>
