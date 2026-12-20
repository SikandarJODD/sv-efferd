<script lang="ts">
	import { page } from "$app/state";
	import { scrollY } from "svelte/reactivity/window";
	import Button from "#lib/components/ui/button/button.svelte";
	import type { Snippet } from "svelte";
	import { fly } from "svelte/transition";
	import CategoryNav from "#lib/components/showcase/category-nav.svelte";
	import { blockCategories } from "#lib/blocks/categories.js";

	let { children }: { children: Snippet } = $props();
	let visible = $derived(typeof scrollY.current === "undefined" ? 600 : scrollY.current > 1200);
	let currentCategory = $derived(
		blockCategories.find((category) => page.url.pathname === `/blocks/${category.slug}`)
	);
</script>

<div>
	<!-- <CategoryNav /> -->
	{#if currentCategory}
		<header
			class="mx-2 mt-2 rounded-l-xl rounded-r-3xl border border-border/80 px-5 py-8 pt-12 sm:mx-1 sm:px-6 md:mt-1 md:py-12 lg:px-7"
		>
			<div class="max-w-7xl">
				<h1 class="text-2xl font-semibold tracking-tight text-foreground sm:text-3xl">
					{currentCategory.label} Blocks
				</h1>
				<p class="mt-2 max-w-2xl text-sm leading-6 text-muted-foreground sm:text-base">
					{currentCategory.description}
				</p>
			</div>
		</header>
	{/if}
	{@render children()}
	{#if visible}
		{@render scrollToTop()}
	{/if}
</div>

{#snippet scrollToTop()}
	<div in:fly={{ y: 20 }} out:fly={{ y: 20 }} class="fixed right-4 bottom-4 z-50">
		<Button
			aria-label="Scroll to top"
			size="icon"
			variant="secondary"
			class="cursor-pointer rounded-full"
			onclick={() => window.scrollTo({ top: 0, behavior: "smooth" })}
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-6 w-6"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					stroke-width="2"
					d="M5 10l7-7m0 0l7 7m-7-7v18"
				/>
			</svg>
		</Button>
	</div>
{/snippet}
