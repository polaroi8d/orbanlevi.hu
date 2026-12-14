<script lang="ts">
	export let projectName: string;
	export let date: string;
	export let description: string;
	export let skills: string;
</script>

<article class="project-card">
	<div class="project-title">
		<h3>{projectName}</h3>
		<span>{date}</span>
	</div>
	<p>{description}</p>
	<div class="skills-line"><span>Toolkit /</span> {skills}</div>
	<div class="project-links"><slot /></div>
</article>
