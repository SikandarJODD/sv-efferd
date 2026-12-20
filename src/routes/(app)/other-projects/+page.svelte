<script lang="ts">
	import { asset } from "$app/paths";
	import {
		libraries,
		otherProjects,
		withProjectUtm,
		type OtherProject
	} from "#lib/components/site/projects.js";
	import { Badge } from "#lib/components/spell/badge/index.js";
	import { Github } from "#lib/components/svgs/index.js";
	import { Button } from "#lib/components/ui/button/index.js";
	import * as Card from "#lib/components/ui/card/index.js";
	import { FaviconLink } from "#lib/components/ui/favicon-link/index.js";
	import { JsonLd, MetaTags } from "svelte-meta-tags";

	const title = "Other projects";
	const siteName = "Svelte Efferd Blocks";
	const siteUrl = "https://sv-efferd.pages.dev/";
	const canonical = new URL("other-projects", siteUrl).href;
	const seoTitle = "Svelte Projects and Libraries by Bhide Svelte";
	const description =
		"Browse Bhide Svelte's projects and libraries for Svelte 5, from animated components and landing page blocks to AI chat UI, data tables, and streaming Markdown.";
	const keywords = [
		"Bhide Svelte",
		"Svelte projects",
		"Svelte libraries",
		"Svelte 5 components",
		"Svelte animations",
		"Svelte marketing blocks",
		"Svelte landing page components",
		"Svelte AI chat components",
		"Svelte particle effects",
		"Svelte data table components",
		"Svelte 3D globes",
		"Svelte dot-matrix loaders",
		"Svelte drawing toolbar",
		"Svelte streaming Markdown",
		"Svelte Drawesome",
		"@sv-pierre/words"
	] as const;
	const socialImage = {
		url: new URL(asset("og.png"), siteUrl).href,
		alt: "Svelte Efferd Blocks preview",
		width: 1200,
		height: 630,
		type: "image/png"
	};
	const projectCards: (OtherProject & { isNew?: boolean })[] = [
		{
			title: "Svelte Form Builder",
			description:
				"Drag and drop fields to build a form. Generate shadcn-svelte code for SvelteKit remote functions, SPAs, or Superforms, with your choice of validation schema.",
			url: "https://forms.bhide.dev",
			github: "https://github.com/SikandarJODD/form-builder",
			slug: "svelte-form-builder",
			badges: ["Zod", "Valibot", "ArkType"],
			isNew: true
		},
		...otherProjects
	];
	const projects = [...projectCards, ...libraries];
	const schema = {
		"@type": "CollectionPage",
		"@id": `${canonical}#webpage`,
		url: canonical,
		name: seoTitle,
		description,
		inLanguage: "en",
		isPartOf: { "@id": `${siteUrl}#website` },
		about: {
			"@type": "Person",
			name: "Bhide Svelte",
			url: "https://bhide.dev"
		},
		breadcrumb: {
			"@type": "BreadcrumbList",
			itemListElement: [
				{ "@type": "ListItem", position: 1, name: "Home", item: siteUrl },
				{ "@type": "ListItem", position: 2, name: title, item: canonical }
			]
		},
		mainEntity: {
			"@type": "ItemList",
			name: "Svelte projects and libraries",
			numberOfItems: projects.length,
			itemListElement: projects.map((project, index) => ({
				"@type": "ListItem",
				position: index + 1,
				item: {
					"@type": "SoftwareSourceCode",
					"@id": `${canonical}#${project.slug}`,
					name: project.title,
					description: project.description,
					url: project.url ?? project.github,
					codeRepository: project.github
				}
			}))
		}
	};
</script>

<MetaTags
	title={seoTitle}
	{description}
	{keywords}
	{canonical}
	openGraph={{
		type: "website",
		title: seoTitle,
		description,
		url: canonical,
		siteName,
		locale: "en_US",
		images: [socialImage]
	}}
	twitter={{
		cardType: "summary_large_image",
		title: seoTitle,
		description,
		image: socialImage.url,
		imageAlt: socialImage.alt,
		site: "@Sikandar_Bhide",
		creator: "@Sikandar_Bhide"
	}}
/>
<JsonLd {schema} />

<main class="mx-auto w-full max-w-4xl px-4 py-12 sm:px-6 sm:py-16">
	<header class="text-center">
		<h1 class="text-3xl font-medium text-foreground">{title}</h1>
		<p class="mt-3 text-sm text-muted-foreground">
			Other projects built by
			<FaviconLink href="https://bhide.dev" rel="noreferrer">Bhide Svelte</FaviconLink>.
		</p>
	</header>

	<section class="mt-10" aria-labelledby="projects-heading">
		<h2 id="projects-heading" class="sr-only">Projects</h2>
		<div class="grid gap-3 sm:grid-cols-2">
			{#each projectCards as project (project.slug)}
				<Card.Root id={project.slug} size="sm" class="gap-3 shadow-none">
					<Card.Header>
						<Card.Title class="flex flex-wrap items-center gap-2">
							<h3>{project.title}</h3>
							{#if project.isNew}
								<Badge variant="emerald" size="sm">New</Badge>
							{/if}
						</Card.Title>
						<Card.Description>{project.description}</Card.Description>
					</Card.Header>
					<Card.Content class="flex-row flex-wrap gap-1.5">
						{#each project.badges as badge (badge)}
							<Badge variant="secondary">{badge}</Badge>
						{/each}
					</Card.Content>
					<Card.Footer class="mt-auto gap-2">
						<Button
							href={withProjectUtm(project.url, project.slug)}
							variant="outline"
							size="sm"
							class="rounded-full px-3 text-[13px] shadow-none"
							target="_blank"
							rel="noopener noreferrer"
							data-s-event={`project_website:${project.slug}`}
						>
							Visit Website
						</Button>
						<Button
							href={withProjectUtm(project.github, `${project.slug}-github`)}
							variant="secondary"
							size="sm"
							class="rounded-full px-3 text-[13px]"
							target="_blank"
							rel="noopener noreferrer"
						>
							<Github data-icon="inline-start" />
							GitHub
						</Button>
					</Card.Footer>
				</Card.Root>
			{/each}
		</div>
	</section>

	<section class="mt-12" aria-labelledby="libraries-heading">
		<h2 id="libraries-heading" class="text-xl font-medium text-foreground">Libraries</h2>
		<p class="mt-2 text-sm text-muted-foreground">Small Svelte packages with a focused job.</p>

		<div class="mt-5 grid gap-3 sm:grid-cols-2">
			{#each libraries as library (library.slug)}
				<Card.Root id={library.slug} size="sm" class="gap-3 shadow-none">
					<Card.Header>
						<Card.Title>
							<h3>{library.title}</h3>
						</Card.Title>
						<Card.Description>{library.description}</Card.Description>
					</Card.Header>
					<Card.Content class="flex-row flex-wrap gap-1.5">
						{#each library.badges as badge (badge)}
							<Badge variant="secondary">{badge}</Badge>
						{/each}
					</Card.Content>
					<Card.Footer class="mt-auto gap-2">
						{#if library.url}
							<Button
								href={withProjectUtm(library.url, library.slug)}
								variant="outline"
								size="sm"
								class="rounded-full px-3 text-[13px] shadow-none"
								target="_blank"
								rel="noopener noreferrer"
								data-s-event={`library_website:${library.slug}`}
							>
								Visit Website
							</Button>
						{/if}
						<Button
							href={withProjectUtm(library.github, `${library.slug}-github`)}
							variant="secondary"
							size="sm"
							class="rounded-full px-3 text-[13px]"
							target="_blank"
							rel="noopener noreferrer"
						>
							<Github data-icon="inline-start" />
							GitHub
						</Button>
					</Card.Footer>
				</Card.Root>
			{/each}
		</div>
	</section>
</main>
