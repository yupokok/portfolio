<script lang="ts">
	/**
	 * Nav bar shown on section pages.
	 * "Back, or read, see, and learn" with pink links + Contact on the right.
	 */
</script>

<nav class="nav">
	<div class="nav-left">
		<a href="/" class="nav-link back">Return to the homepage</a>
	</div>
	<a href="/contact" class="nav-link contact">or send me an email</a>
</nav>

<style>
	.nav {
		display: flex;
		justify-content: space-between;
		align-items: baseline;
		padding: var(--page-padding-y) var(--page-padding-x);
		font-size: clamp(1.25rem, 2.5vw, 2rem);
		font-weight: 400;
		letter-spacing: -0.01em;
	}

	.nav-left {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: 0;
	}

	.nav-link {
		transition: opacity 0.2s ease;
	}

	.nav-link:hover {
		opacity: 0.7;
	}

	.back {
		color: var(--color-body);
	}


	.contact {
		color: var(--color-body);
		flex-shrink: 0;
	}
</style>
