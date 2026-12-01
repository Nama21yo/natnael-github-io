<script lang="ts">
	import { onMount } from "svelte";
	import { goto } from "$app/navigation";
	import { resolve } from "$app/paths";

	const target = resolve("/presentations/consensus-contributions/");

	onMount(() => {
		goto(resolve("/presentations/consensus-contributions/"), { replaceState: true });
	});
</script>

<svelte:head>
	<title>Quarter Two Report has moved</title>
	<meta http-equiv="refresh" content={`0; url=${target}`} />
	<link rel="canonical" href={target} />
</svelte:head>

<section class="mx-auto max-w-3xl px-5 py-24">
	<p class="text-lg">
		The Lean Quarter Two deck is now part of the
		<a class="font-bold underline" href={target}>Quarter Two Report</a>.
	</p>
</section>
