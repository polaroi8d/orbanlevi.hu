<script lang="ts">
	import { onMount } from 'svelte';

	export let logo: string = '';
	export let position: string = '';
	export let companyName: string;
	export let companyUrl = '';
	export let description: string;
	export let skills = '';
	export let dateIntervall: string;
	// Optional YYYY-MM start month for ongoing roles.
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

	$: duration = startMonth
		? currentDate
			? ongoingDuration(startMonth, currentDate)
			: ''
		: dateIntervall.split(' · ')[1] || '';
</script>

<article class="experience-entry">
	<div class="experience-header">
		<div class="experience-identity">
			{#if logo}
				<div class="company-logo">
					<img src="companies/{logo}" alt={companyName} />
				</div>
			{/if}
			<div class="role-info">
				<h3>{position || companyName}</h3>
				{#if companyUrl}<a href={companyUrl} target="_blank" rel="noreferrer" class="company-name"
						>{companyName} ↗</a
					>{:else}<span class="company-name">{companyName}</span>{/if}
				<div class="role-date">
					{dateIntervall.split(' · ')[0]}{#if duration}
						· <span class="font-bold">{duration}</span>{/if}
				</div>
			</div>
		</div>
	</div>
	<div class="experience-description">
		{description}
	</div>
	{#if skills}
		<div class="skills-line">
			<span>Toolkit /</span>
			{skills}
		</div>
	{/if}
</article>
