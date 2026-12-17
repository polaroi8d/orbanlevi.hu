<!--
	Shared shell for /feedback and /feedback/thanks. Same look as the home page.
	These pages are deliberately unlisted and private: no analytics, noindex.
	Keep it that way. The only third-party script is the Web3Forms hCaptcha loader
	on the form page.
-->
<script>
	import SiteFooter from '$lib/SiteFooter.svelte';
	import SiteHeader from '$lib/SiteHeader.svelte';
</script>

<svelte:head>
	<meta name="robots" content="noindex" />
</svelte:head>

<div class="page">
	<SiteHeader />
	<main>
		<slot />
	</main>
	<SiteFooter />
</div>
