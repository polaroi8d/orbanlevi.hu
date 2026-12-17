<script lang="ts">
	// The analytics script lives in this page's <svelte:head>, not app.html,
	// so /feedback stays free of third-party tracking.
	import { onMount } from 'svelte';
	import ExperienceComponent from '$lib/ExperienceComponent.svelte';
	import ProjectComponent from '$lib/ProjectComponent.svelte';
	import SiteFooter from '$lib/SiteFooter.svelte';
	import SiteHeader from '$lib/SiteHeader.svelte';

	// Collapsed sections open themselves when a link or URL points at them.
	function openSection(id: string) {
		const section = id ? document.getElementById(id) : null;
		if (section instanceof HTMLDetailsElement) section.open = true;
	}

	onMount(() => {
		const fromHash = () => openSection(decodeURIComponent(location.hash.slice(1)));
		const fromClick = (event: MouseEvent) => {
			const link = event.target instanceof Element ? event.target.closest('a[href*="#"]') : null;
			if (link instanceof HTMLAnchorElement && link.pathname === location.pathname) {
				openSection(decodeURIComponent(link.hash.slice(1)));
			}
		};
		fromHash();
		window.addEventListener('hashchange', fromHash);
		document.addEventListener('click', fromClick);
		return () => {
			window.removeEventListener('hashchange', fromHash);
			document.removeEventListener('click', fromClick);
		};
	});
</script>

<svelte:head>
	<title>Levente Orban :: engineer, builder & human</title>
	<meta
		name="description"
		content="The personal homepage of Levente Orban. Engineering, open-source projects, communities, and life beyond the keyboard."
	/>
	<script
		defer
		src="https://analytics.dalev.hu/script.js"
		data-website-id="264a3a28-57da-4171-889c-91b7130e5731"
	></script>
</svelte:head>

<div class="page" id="top">
	<SiteHeader />

	<main>
		<section class="intro" aria-labelledby="about">
			<h1 id="about">About</h1>
			<img class="portrait" src="profile.png" alt="Levente Orban" width="192" height="192" />
			<p>
				I'm Levente, an engineer and co-founder based in Szeged, Hungary. I build production
				software, open-source infrastructure, and new products from concept to launch.
			</p>
			<p>
				My background spans backend development, cloud infrastructure, product leadership, and
				JavaScript-engine development, from working on JerryScript at the
				<a href="https://www.sed.inf.u-szeged.hu/" target="_blank" rel="noreferrer"
					>University of Szeged</a
				>
				to co-founding
				<a href="https://dyrectorio.com" target="_blank" rel="noreferrer">dyrector.io</a>.
			</p>
			<p>
				Right now I'm benchmarking open-weight language models across evaluation harnesses and on
				NVIDIA Spark GB10 hardware.
			</p>
			<p>
				Alongside engineering, I organize technology communities like
				<a href="https://szegedsync.hu/" target="_blank" rel="noreferrer">szegedsync</a> that bring engineers
				and product people together to learn and exchange ideas.
			</p>
			<p>
				You can find me on
				<a href="https://github.com/polaroi8d" target="_blank" rel="noreferrer">GitHub</a>
				and
				<a href="https://www.linkedin.com/in/orbanlevi" target="_blank" rel="noreferrer">LinkedIn</a
				>.
			</p>
		</section>

		<section aria-labelledby="experience">
			<h2 id="experience">Experience</h2>
			<ul class="entries">
				<ExperienceComponent
					position="LLM inference & benchmarking"
					companyName="Independent work"
					description="Benchmarking open-weight language models across different evaluation harnesses and on NVIDIA Spark GB10 hardware. Hosting and serving models with vLLM, testing inference throughput and latency, and investigating GPU and memory trade-offs in local model serving."
					skills="Open-weight models, evaluation harnesses, vLLM, LLM inference, benchmarking, NVIDIA Spark GB10, Python"
					dateIntervall="May 2026 – present"
					startMonth="2026-05"
				/>
				<ExperienceComponent
					position="Technical Product Lead"
					companyName="Scolia Technologies Ltd."
					companyUrl="https://scoliadarts.com"
					description="Led the launch of a new product line from concept to market, owning both technical delivery and product management. Architected backend services, established CI/CD pipelines, and managed cloud infrastructure. Conducted customer discovery and go-to-market planning, and drove first-customer acquisition and sales."
					skills="Technical leadership, backend architecture, CI/CD, cloud infrastructure, customer discovery, product launch"
					dateIntervall="Sep 2025 – May 2026 · 8 mos"
				/>
				<ExperienceComponent
					position="Infrastructure Engineer (contract)"
					companyName="UniCredit"
					companyUrl="https://unicredit.com"
					description="Supported migration to containerized infrastructure and optimized CI/CD pipelines for an enterprise banking environment. Worked on infrastructure improvements using Kubernetes and containerization."
					skills="Containerization, Kubernetes, infrastructure engineering, DevOps, CI/CD"
					dateIntervall="Jun 2022 – Dec 2025 · 3 yrs 6 mos"
				/>
				<ExperienceComponent
					position="Co-founder"
					companyName="dyrector.io"
					companyUrl="https://dyrectorio.com"
					description="Co-founded an open-source infrastructure product and owned product delivery from discovery through implementation and launch. Coordinated engineering, design, and customer perspectives; used user feedback to identify improvements and new features; and made technical and product decisions across the development lifecycle."
					skills="Open-source development, engineering and team management, product management, Azure, Kubernetes, fundraising, customer discovery"
					dateIntervall="Dec 2020 – Dec 2025 · 5 yrs"
				/>
				<ExperienceComponent
					position="Product Manager (contract)"
					companyName="Sunilium"
					companyUrl="https://sunilium.com"
					description="In my role as a product manager at Sunilium, I managed products throughout their life cycle, conducting research to understand customer needs. I ensured the business focused on building the right product by developing an overarching product strategy. Defining specifications and requirements, I guided and oversaw the design, development, launch, and marketing of the product."
					skills="Product design, UI/UX, strategic thinking, product management, business savvy, Figma, customer feedback, project management"
					dateIntervall="Jun 2019 – Dec 2021 · 2 yrs 6 mos"
				/>
				<ExperienceComponent
					position="Software Engineer"
					companyName="Bishop & Co."
					companyUrl="https://bishop-co.com/"
					description="Built backend features for medical software projects, including Medipredict, using Java and Spring Boot. Improved CI/CD workflows alongside feature development."
					skills="Java, Spring Boot, Hibernate, AWS, CI/CD, GitLab, Docker, TypeScript, Node.js, PHP"
					dateIntervall="Jun 2017 – Dec 2020 · 3 yrs 6 mos"
				/>
				<ExperienceComponent
					position="Software Developer"
					companyName="SZTE SED"
					companyUrl="https://www.sed.inf.u-szeged.hu/"
					description="Contributed to JerryScript, a JavaScript engine for resource-constrained devices. Collaborated with a senior developer to build a debugger client, working with C and Python."
					skills="Embedded engineering, C, Python, JavaScript engine, Git"
					dateIntervall="Jan 2016 – May 2017 · 1 yr 4 mos"
				/>
			</ul>
		</section>

		<details class="fold" id="projects">
			<summary><h2>Side projects</h2></summary>
			<ul class="entries">
				<ProjectComponent
					projectName="AlmanacAI"
					date="2026"
					description="AlmanacAI is a RAG agent for agriculture that helps Hungarian farmers make better decisions with their own field data. Soil sensors measure moisture at several depths, satellite imagery shows the whole field, and a water-balance model turns the raw readings into millimetres and dates. Farmers ask questions in Hungarian, like when and how much to irrigate a field, and get answers with numbers and the data behind them. I built it independently as the technical lead and implemented the whole system: sensor integration, a time-series database for every measurement, and the agent itself, built with LangChain, traced with Langfuse and orchestrated on Azure Foundry."
					skills="RAG, AI agents, LangChain, Langfuse, Azure Foundry, time-series database, IoT sensors, technical leadership"
				>
					<a href="https://almanacai.hu/" target="_blank" rel="noreferrer">almanacai.hu</a>
				</ProjectComponent>
				<ProjectComponent
					projectName="Cactoide"
					date="2025"
					description="Cactoide is a federated, mobile-first open-source RSVP platform. It's designed as an alternative to Meetup.com, Eventbrite and Partiful for small companies and groups that want a simple, self-hostable way to organize events without platform lock-in."
					skills="Full-stack, product management, open-source"
				>
					<a href="https://github.com/polaroi8d/cactoide" target="_blank" rel="noreferrer">Code</a>
					·
					<a href="https://news.ycombinator.com/item?id=45045116" target="_blank" rel="noreferrer"
						>Reached the Hacker News front page</a
					>
				</ProjectComponent>
				<ProjectComponent
					projectName="XOR CNCF Quiz"
					date="2022"
					description="XOR Quiz is a quiz where you have to guess the CNCF project based on its value proposition. In the CNCF, each project has a rather elusive one-liner, making it challenging to figure out what the project actually does. That's why a colleague and I created a quiz where you have to guess the project based on its one-liner and a couple of hints. The plan was to do it overnight, so we started around noon on a weekend and had it done and lunch by the next morning. Obviously, the whole thing was a joke."
					skills="Svelte, TypeScript, TailwindCSS, product management"
				>
					<a
						href="https://www.producthunt.com/products/xor-quiz#xor-quiz"
						target="_blank"
						rel="noreferrer">Product Hunt</a
					>
				</ProjectComponent>
				<ProjectComponent
					projectName="Barbacoa"
					date="2021"
					description="Barbacoa is an application designed to assist chefs and hobbyists during BBQ cooking. We developed the application for a festival where we tried to validate the product's legitimacy. My task involved the development of the product design, brainstorming about additional features, and, of course, creating the UI for the application."
					skills="Product management, design, UX/UI, Figma"
				>
					<a
						href="https://dribbble.com/shots/23159030-Barbacoa-BBQ-Mobile-App"
						target="_blank"
						rel="noreferrer">Dribbble</a
					>
				</ProjectComponent>
				<ProjectComponent
					projectName="Flamny"
					date="2021"
					description="The idea for the Flamny application originated from a casual conversation among friends. The purpose of the application was to simplify cooking-related tasks, including shopping and administrative matters. We developed the application with friends, and my responsibilities included designing the interfaces and writing backend code. Although we later validated the application, unfortunately, we didn't achieve a strong product-market fit, leading us to discontinue the development."
					skills="TypeScript, Node.js, NestJS, Prisma, GitLab CI/CD, product design, Figma"
				>
					<a href="https://flamny.hypesync.io/" target="_blank" rel="noreferrer">Landing page</a>
				</ProjectComponent>
				<ProjectComponent
					projectName="Helios Platform"
					date="2020"
					description="Helios is an application framework that helps enterprises manage all of their business applications in one place. I worked with the stakeholders and developers to design the interfaces, making the application as user-friendly and easy to use as possible. We completed the project through Sunilium, and it has been in daily use since then, successfully sold to multiple clients."
					skills="Product management, product owner, Figma"
				>
					<a href="https://sunilium.com/docs/Helios_Platform.pdf" target="_blank" rel="noreferrer"
						>Introductory document</a
					>
				</ProjectComponent>
				<ProjectComponent
					projectName="Parkela"
					date="2019"
					description="Parkela is a parking system made of two applications, and I was the product manager on both. One of them is Parkela City, a city parking application that I designed. The project included a parking barrier opened and closed through the application, so users could reserve specific parking spaces in advance."
					skills="Design thinking, product management, leadership, Figma, UX/UI"
				>
					<a
						href="https://dribbble.com/shots/23193559-Parkela-Mobile-Application"
						target="_blank"
						rel="noreferrer">Dribbble</a
					>
				</ProjectComponent>
				<ProjectComponent
					projectName="MyAux"
					date="2018"
					description="MyAux is a Q&A mobile app with an income opportunity. There are experts in many fields, but they are hard to reach. Through the application, users could find knowledgeable people in different domains and ask them questions, and experts could earn money by answering. My task was to develop the product in close collaboration with the owners and continuously iterate on the design."
					skills="Design, UX/UI, Sketch, Adobe XD"
				/>
			</ul>
		</details>

		<details class="fold" id="community">
			<summary><h2>Community & interests</h2></summary>
			<ul class="dash-list">
				<li>
					Founder & organizer of
					<a href="https://szegedsync.hu/" target="_blank" rel="noreferrer">szegedsync</a>, a
					next-generation tech meetup series in Szeged focused on real-world software, product, and
					AI topics, with talks, workshops, and community building.
				</li>
				<li>
					Organizer of
					<a href="https://kcdbudapest.hu/" target="_blank" rel="noreferrer">KCD Budapest 2025</a>,
					the CNCF-supported Kubernetes Community Day that finally came to Budapest.
				</li>
				<li>
					Organizer of
					<a href="https://www.meetup.com/cloud-native-szeged/" target="_blank" rel="noreferrer"
						>Cloud Native Szeged</a
					>, a meetup series on Kubernetes, GitOps, DevOps, and related topics. More than 8 events
					hosted at different companies, followed by pizza, beer, and good conversations.
				</li>
				<li>
					Co-founder of the
					<a href="https://zenoazurben.hu/" target="_blank" rel="noreferrer">Zénó az űrben</a>
					initiative with my wife. Since Christmas 2021 we've run more than 5 donation drives for children
					in foster care and collected more than 5,000 EUR.
				</li>
				<li>
					Multiple-time
					<a href="https://www.balaton-atuszas.hu/en/" target="_blank" rel="noreferrer"
						>Lake Balaton cross swim</a
					>
					finisher (5.2 km, Révfülöp to Balatonboglár).
				</li>
				<li>
					Half-marathon runner, PB
					<a
						href="https://www.strava.com/activities/12971137764/overview"
						target="_blank"
						rel="noreferrer">1:33:58 (4:24 min/km)</a
					>. Since October 2022 my goal is at least 100 km a month and a half-marathon every month.
					Follow along on
					<a href="https://www.strava.com/activities/11026454769" target="_blank" rel="noreferrer"
						>Strava</a
					>.
				</li>
			</ul>
		</details>

		<details class="fold" id="achievements">
			<summary><h2>Achievements</h2></summary>
			<ul class="dash-list">
				<li>
					<a
						href="https://korido.hu/?2026Continental_result&id=52#52"
						target="_blank"
						rel="noreferrer">3rd place (age 30–39), CONTINENTAL Futófesztivál half marathon</a
					>
					<span class="meta">· Sep 2026</span>
					<p class="note">21.1 km in 1:49:54, 15th of 58 finishers overall.</p>
				</li>
				<li>
					<a href="https://www.strava.com/activities/14445163942" target="_blank" rel="noreferrer"
						>3rd place, Triton Trail</a
					>
					<span class="meta">· May 2025</span>
					<p class="note">Team trail race of three: 63 km with 2,876 m of elevation.</p>
				</li>
				<li>
					<a href="https://www.strava.com/activities/10881428988" target="_blank" rel="noreferrer"
						>2nd place, III. Martelyi Keringő</a
					>
					<span class="meta">· Mar 2024</span>
					<p class="note">
						Six-hour relay run in teams of two, switching every hour: 70 laps, about 72 km.
					</p>
				</li>
				<li>
					<a href="https://www.strava.com/activities/9903405512" target="_blank" rel="noreferrer"
						>Winner, II. SWIM&RUN</a
					>
					<span class="meta">· Oct 2023</span>
					<p class="note">500 m swim and 5 km run in 00:29:34.</p>
				</li>
				<li>
					Finalist, EuroAsian Startup Hackathon <span class="meta">· Nov 2019</span>
					<p class="note">
						3rd of 15 international teams at HackMeOut in Tbilisi, Georgia, part of the Euro-Asian
						Startup Awards. We built Mentlify, an education platform connecting students with
						mentors from business, on a full scholarship from the Visegrad Fund.
					</p>
				</li>
			</ul>
		</details>

		<details class="fold" id="certifications">
			<summary><h2>Certifications</h2></summary>
			<ul class="dash-list">
				<li>AZ-204 Azure Developer Associate</li>
				<li>AZ-400 DevOps Engineer Expert</li>
				<li>Lifeguard (ID V117-2012), VMSZ (Water Rescue Services of Hungary)</li>
				<li>Open Water Diver (OWD 5708-H), UEF</li>
				<li>Advanced Open Water Diver (AOWD NO-2713011130), PADI</li>
				<li>L1 Freediver, Molchanovs, 2023</li>
				<li>W1 Freediver, Molchanovs, 2024</li>
			</ul>
		</details>

		<details class="fold" id="press">
			<summary><h2>Podcasts & articles</h2></summary>
			<p class="meta">All in Hungarian.</p>
			<ul class="dash-list">
				<li>
					<a href="https://www.youtube.com/watch?v=ZU6ql5Wlcs0" target="_blank" rel="noreferrer"
						>FollowThePattern Podcast EP4: Cégalapítás nyílt forráskódú termékkel</a
					>
					<span class="meta">· Podcast · Oct 2023</span>
				</li>
				<li>
					<a href="https://www.youtube.com/watch?v=stT00fK58Hk" target="_blank" rel="noreferrer"
						>CodeYardFactory Stream: „A Software Development Lifecycle-t megfeleltettük a
						filmkészítéssel”</a
					>
					<span class="meta">· Podcast · May 2023</span>
				</li>
				<li>
					<a href="https://www.youtube.com/watch?v=XrTYFEXsguo" target="_blank" rel="noreferrer"
						>Őrültech Podcast: Sose voltunk még ennyire tech</a
					>
					<span class="meta">· Podcast · Dec 2022</span>
				</li>
				<li>
					<a
						href="https://www.yumpu.com/hu/document/read/66027546/computerworld-magazin-20211201-lii-evfolyam-23-szam/16"
						target="_blank"
						rel="noreferrer">ComputerWorld: Egyszerűsítés a felhőben</a
					>
					<span class="meta">· Article · Dec 2021</span>
				</li>
				<li>
					<a
						href="https://24.hu/tech/2021/09/30/web-summit-magyar-startup-dyrector-io/"
						target="_blank"
						rel="noreferrer"
						>24.hu: Magyar startup is lesz a világ egyik legnagyobb technológiai rendezvényén</a
					>
					<span class="meta">· Article · Sep 2021</span>
				</li>
				<li>
					<a
						href="https://u-szeged.hu/sztehirek/2019-november/otletversenyt-tartottak"
						target="_blank"
						rel="noreferrer">SZTE Hírek: Ötletversenyt tartottak a szegedi egyetemen</a
					>
					<span class="meta">· Article · Nov 2019</span>
				</li>
			</ul>
		</details>

		<details class="fold" id="life">
			<summary><h2>Life beyond work</h2></summary>
			<ul class="photos">
				<li>
					<img
						src="life/lifeImages01.png"
						alt="Wedding walk beside the Danube in Budapest"
						loading="lazy"
					/>
				</li>
				<li><img src="life/lifeImages02.png" alt="Celebrating with friends" loading="lazy" /></li>
				<li>
					<img
						src="life/lifeImages03.png"
						alt="Finisher medal at the swim and run competition"
						loading="lazy"
					/>
				</li>
				<li><img src="life/lifeImages04.png" alt="Ready for a scuba dive" loading="lazy" /></li>
				<li>
					<img
						src="life/lifeImages05.png"
						alt="Enjoying a glass of wine in the sunshine"
						loading="lazy"
					/>
				</li>
				<li>
					<img
						src="life/lifeImages06.png"
						alt="Dressed up for a celebration together"
						loading="lazy"
					/>
				</li>
				<li><img src="life/lifeImages07.png" alt="Out for a run" loading="lazy" /></li>
				<li>
					<img src="life/lifeImages08.png" alt="With a friend by Lake Balaton" loading="lazy" />
				</li>
			</ul>
		</details>

		<details class="fold" id="contact">
			<summary><h2>Contact</h2></summary>
			<p>
				Software, communities, or something interesting? Drop me a line at
				<a href="mailto:leventeorb@gmail.com">leventeorb@gmail.com</a>.
			</p>
		</details>
	</main>

	<SiteFooter />
</div>
