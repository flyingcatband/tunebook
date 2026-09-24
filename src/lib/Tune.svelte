<script lang="ts">
	import { BROWSER } from 'esm-env';
	import pkg, { type Selector, type TuneObjectArray } from 'abcjs';
	const { renderAbc } = pkg;
	import { type Writable } from 'svelte/store';
	import { tick, untrack } from 'svelte';
	let dots: HTMLDivElement | undefined = $state();
	interface Props {
		/** The number of semitones to transpose all tunes by
		 *
		 * For example, to make a Bb folder, set this to 2
		 * and to make a Eb folder, set this to -3
		 */
		globalTransposition?: number;
		/** The number of semitones to transpose this tune by */
		tuneOffset: Writable<number>;
		/** The ABC for the tune you want to display */
		abc: string;
		/** The font family to use for text rendered as part of the ABC */
		fontFamily?: string | undefined;
		staffwidth?: number | undefined;
		fontSize?: number;
		titleSize?: number;
		showTransposition?: boolean;
		renderedAbc?: TuneObjectArray;
		onrerenderedAbc?: (aspectRatio: number) => void;
	}

	let {
		globalTransposition = 0,
		tuneOffset,
		abc,
		fontFamily = undefined,
		staffwidth = undefined,
		fontSize = 12,
		titleSize = fontSize + 6,
		showTransposition = true,
		renderedAbc = $bindable(),
		onrerenderedAbc
	}: Props = $props();

	let aspectRatio = $state(0);
	let svg: SVGElement | undefined = $state(undefined);
	async function updateSvg() {
		await tick();
		if (dots) {
			onrerenderedAbc?.(aspectRatio);
		}
		svg = dots?.getElementsByTagName('svg')?.[0];
		if (typeof fontFamily !== 'undefined') {
			let fontStr = fontFamily;
			svg?.querySelectorAll('g[data-name=ending] text').forEach((elem) => {
				elem.setAttribute('font-family', fontStr);
			});
		}
		if (svg && showTransposition && $tuneOffset !== 0) {
			const titleEl = svg.querySelector('text[data-name="title"]');
			if (titleEl) {
				const subtitle = document.createElementNS('http://www.w3.org/2000/svg', 'text');
				subtitle.setAttribute('stroke', 'none');
				subtitle.setAttribute('font-size', `${fontSize + 2}`);
				subtitle.setAttribute('font-style', 'normal');
				subtitle.setAttribute('font-family', fontFamily ?? 'sans-serif');
				subtitle.setAttribute('font-weight', 'normal');
				subtitle.setAttribute('text-decoration', 'none');
				subtitle.setAttribute('text-anchor', 'middle');
				subtitle.setAttribute('x', titleEl.getAttribute('x')!);
				const titleY = parseFloat(titleEl.getAttribute('y')!);
				subtitle.setAttribute('y', `${titleY + titleSize * 0.9}`);
				subtitle.setAttribute('fill', 'currentColor');
				subtitle.textContent = transpose_summary;
				titleEl.parentElement!.insertBefore(subtitle, titleEl.nextSibling);
			}
		}
	}

	// Normalize repeats to start at the beginning of a line rather than the end of the previous line
	// abcjs displays repeats where written in the abc, so it looks weird if we don't do this
	let amendedAbc = $derived(abc.replace(/\|: *\n/g, '||\n|:').replace(/::.*\n/g, ':|\n|:'));
	let tuneOffsetMagnitude = $derived((($tuneOffset % 12) + 12) % 12);
	let transposeName = $derived(
		globalTransposition === 0
			? tuneOffsetMagnitude === 2
				? '(for B♭ instruments)'
				: tuneOffsetMagnitude === 9
					? '(for E♭ instruments)'
					: ''
			: ''
	);
	let transpose_summary = $derived(
		`Transposed ${$tuneOffset > 0 ? '+' : ''}${$tuneOffset} ${transposeName}`.trim()
	);
	let moreAmendedAbc = $derived(
		'%%topspace 0\n%%titlespace 0\n%%subtitlespace 0\n%%composerspace 0\n%%musicspace 0\n%%textspace 0\n' +
			amendedAbc
	);

	function renderAbcWithFormatting(targetElement: Selector) {
		let format = fontFamily
			? {
					titlefont: `${fontFamily} Bold ${titleSize}`,
					subtitlefont: `${fontFamily} ${fontSize}`,
					composerfont: `${fontFamily} ${fontSize}`,
					historyfont: `${fontFamily} ${fontSize}`,
					partsfont: `${fontFamily} ${fontSize}`,
					tempofont: `${fontFamily} ${fontSize}`,
					infofont: `${fontFamily} ${fontSize}`,
					gchordfont: `${fontFamily} ${fontSize}`,
					annotationfont: `${fontFamily} ${fontSize}`,
					textfont: `${fontFamily} ${fontSize}`,
					vocalfont: `${fontFamily} ${fontSize}`,
					wordsfont: `${fontFamily} ${fontSize}`
				}
			: {};

		return renderAbc(targetElement, moreAmendedAbc, {
			format,
			visualTranspose: globalTransposition + $tuneOffset,
			selectTypes: false,
			responsive: 'resize',
			expandToWidest: true,
			// This makes typescript happy that staffwidth is not undefined
			// If staffwidth is defined, add it as a property, else splat {} to avoid adding staffwidth
			...((staffwidth && { staffwidth }) || {})
		});
	}

	$effect.pre(() => {
		if (dots && BROWSER) {
			renderedAbc = renderAbcWithFormatting(dots);
			untrack(() => {
				const svg = renderedAbc![0]?.engraver?.renderer.paper.svg;
				let [, , width, height] = svg
					?.getAttribute('viewBox')
					?.toString()
					.split(' ')
					.map(parseFloat) || [0, 0, 0, 0];
				if (height > 0) {
					aspectRatio = width / height;
				}
				untrack(updateSvg);
			});
		} else {
			untrack(() => {
				renderedAbc = renderAbcWithFormatting('*');
				const svg = renderedAbc[0]?.engraver?.renderer.paper.svg;
				let [, , width, height] = svg
					?.getAttribute('viewBox')
					?.toString()
					.split(' ')
					.map(parseFloat) || [0, 0, 0, 0];
				if (height > 0) {
					aspectRatio = width / height;
				}
			});
		}
	});
</script>

<div bind:this={dots}></div>

<style>
	div :global(svg) {
		width: 100%;
	}

	div {
		width: max-content;
		margin-inline: auto;
		user-select: none;
	}
</style>
