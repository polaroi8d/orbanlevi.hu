<script lang="ts">
	export let projectName: string;
	export let date: string;
	export let description: string;
	export let skills: string;
</script>

<li class="entry">
	<div class="entry-head">
		<h3>{projectName}</h3>
		<span class="meta">{date}</span>
	</div>
	<p>{description}</p>
	<p class="meta">{skills}</p>
	{#if $$slots.default}
		<p><slot /></p>
	{/if}
</li>
