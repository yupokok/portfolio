<script lang="ts">
	import SectionLayout from '$lib/components/SectionLayout.svelte';
</script>

<SectionLayout title="Draws">
	<h1 class="section-title">My blog</h1>
	<p class="section-placeholder">Content coming soon.</p>
</SectionLayout>

<style>
	.section-title {
		font-size: 35px;
		font-weight: 500;
		color: var(--color-bold);
		margin-bottom: 1rem;
	}

	.section-placeholder {
		font-size: 1.125rem;
		color: var(--color-body);
		font-weight: 400;
	}
</style>
