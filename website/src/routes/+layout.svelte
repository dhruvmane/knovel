<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/images/knovel/eye.svg';
	import Footer from "#lib/components/Sections/Footer.svelte"

	import type { LayoutData } from "./$types"
	import type { Snippet } from "svelte"
	let { data, children }: { data: LayoutData, children: Snippet } = $props();
	import { ApplicationState, setApplication } from '#lib/modules/app.svelte.ts';
	const user = $derived(data.user)
	const app = new ApplicationState(data.user)
	setApplication(app)
	$effect.pre(() => {
		app.user = data.user;
	})
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>knovel - Read and Write Webnovels for Free!</title>
</svelte:head>

<main class="page">
    {@render children()}
</main>

<div class="bg text-text/75 flex-1 flex flex-col mx-auto gap-2 min-w-0 p-1 mt-10">
    <section class="min-w-0">
        <Footer />
    </section>
</div>
