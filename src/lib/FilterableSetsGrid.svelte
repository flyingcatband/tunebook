<script lang="ts">
	import FilterSets from '#lib/FilterSets.svelte';
	import SetPreview from '#lib/SetPreview.svelte';
	import type { Snippet } from 'svelte';
	import type { Folder, Section, Set } from './types/index.js';

	interface Props {
		/** The folder to display sets from */
		folder: Folder;
		/** The font family to use for text rendered as part of the ABC */
		tuneFont?: string | undefined;
		/** The title to display above the filter checkboxes */
		filtersTitle?: string | undefined;
		/** Whether to hide the names of sections in the grid */
		hideSectionNames?: boolean | undefined;
		/** A list of ABC headers to display, specified as a string (e.g. 'TCBN') */
		displayAbcFields?: string | undefined;
		/** Should the set-level text notes be displayed? */
		showNotes?: boolean | undefined;
		/** Should the set-level tags be displayed? */
		showTags?: boolean | undefined;
		/**
		 * The base path for the links to sets Set this if you have a base path
		 * for the site e.g. 'tunes/' if the tunebook is hosted at
		 * 'https://example.com/tunes/'
		 */
		basePath?: string | undefined;
		/** A function to determine if a set should be visible.
		 *
		 * This is additional filtering on top of the filter by section checkboxes
		 */
		isSetVisible?: (set: Set) => boolean;
		/** Whether to show a box for searching by set name, tag or tune title */
		showSearch?: boolean;
		/** Additional controls to add before the list of sets */
		children?: Snippet;
	}

	let {
		folder,
		tuneFont = undefined,
		filtersTitle = undefined,
		displayAbcFields = undefined,
		showNotes = undefined,
		showTags = undefined,
		hideSectionNames = false,
		basePath = undefined,
		isSetVisible = () => true,
		showSearch = false,
		children: myChildren = undefined
	}: Props = $props();

	let search = $state('');
	let searchTerms = $derived(normalise(search).split(' ').filter(Boolean));

	/** Ignore case, accents and punctuation, so "cooleys" finds "Cooley's" */
	function normalise(text: string): string {
		return text
			.normalize('NFD')
			.replace(/[\p{M}'‘’]/gu, '')
			.replace(/[^\p{L}\p{N}]+/gu, ' ')
			.toLowerCase();
	}

	function isShown(set: Set): boolean {
		if (!isSetVisible(set)) return false;
		if (!searchTerms.length) return true;
		const titles = set.content.flatMap((tune) => tune.abc.match(/^T:.*/gm) ?? []);
		const text = normalise(
			[set.name, ...set.tags, ...titles.map((title) => title.slice(2))].join('\n')
		);
		return searchTerms.every((term) => text.includes(term));
	}
</script>

<FilterSets {folder} {filtersTitle}>
	{#snippet children({ visibleSections })}
		{#if showSearch}
			<input
				bind:value={search}
				type="search"
				aria-label="Search sets and tunes"
				placeholder="Search sets and tunes"
			/>
		{/if}
		{@render myChildren?.()}

		{#snippet setsFrom(section: Section)}
			{#each section.content as set}
				{#if isShown(set)}
					<SetPreview
						{set}
						{tuneFont}
						{displayAbcFields}
						{showNotes}
						{showTags}
						{basePath}
						headingTy={hideSectionNames ? 'h2' : 'h3'}
					/>
				{/if}
			{/each}
		{/snippet}

		{#if hideSectionNames}
			<div class="set-list">
				{#each visibleSections as section}
					{@render setsFrom(section)}
				{/each}
			</div>
		{:else}
			{#each visibleSections as section}
				{#if !searchTerms.length || section.content.some(isShown)}
					<h2>{section.name}</h2>
					<div class="set-list">{@render setsFrom(section)}</div>
				{/if}
			{/each}
		{/if}
		{#if searchTerms.length && !visibleSections.some((section) => section.content.some(isShown))}
			<p>No sets match your search</p>
		{/if}
	{/snippet}
</FilterSets>

<style lang="postcss">
	.set-list {
		display: flex;
		flex-wrap: wrap;
		gap: 1.5rem;
		justify-content: center;
		margin: 1rem 0 2rem;
	}
	input {
		display: block;
		margin: 1rem auto;
		width: 20rem;
		max-width: 90vw;
		box-sizing: border-box;
		font-size: 1rem;
	}
	p {
		text-align: center;
	}
</style>
