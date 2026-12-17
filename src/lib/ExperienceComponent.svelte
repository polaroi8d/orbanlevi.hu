<script lang="ts">
	import { onMount } from 'svelte';

	export let position: string;
	export let companyName: string;
	export let companyUrl = '';
	export let description: string;
	export let skills = '';
	/** e.g. "Sep 2025 – May 2026 · 8 mos". The part after " · " is the length. */
	export let dateIntervall: string;
	/** Optional YYYY-MM start month for ongoing roles; the length is computed. */
	export let startMonth = '';
	let currentDate: Date | undefined;

	onMount(() => {
		currentDate = new Date();
	});

	function ongoingDuration(start: string, now: Date): string {
		const [year, month] = start.split('-').map(Number);
		const months = Math.max(1, (now.getFullYear() - year) * 12 + now.getMonth() - (month - 1) + 1);
		const years = Math.floor(months / 12);
		const remainingMonths = months % 12;
		return [
			years ? `${years} ${years === 1 ? 'yr' : 'yrs'}` : '',
			remainingMonths ? `${remainingMonths} ${remainingMonths === 1 ? 'mo' : 'mos'}` : ''
		]
			.filter(Boolean)
			.join(' ');
	}

	$: [dates, fixedDuration = ''] = dateIntervall.split(' · ');
	$: duration = startMonth
		? currentDate
			? ongoingDuration(startMonth, currentDate)
			: ''
		: fixedDuration;
</script>

<li class="entry">
	<div class="entry-head">
		<h3>{position}</h3>
		<span class="meta"
			>{dates}{#if duration}&nbsp;· {duration}{/if}</span
		>
	</div>
	<p class="entry-sub">
		{#if companyUrl}<a href={companyUrl} target="_blank" rel="noreferrer">{companyName}</a
			>{:else}{companyName}{/if}
	</p>
	<p>{description}</p>
	{#if skills}
		<p class="meta">{skills}</p>
	{/if}
</li>
