<script lang="ts">
	// Import all modular components
	import AmbientBackground from '$lib/components/AmbientBackground.svelte';
	import Navbar from '$lib/components/Navbar.svelte';
	import Hero from '$lib/components/Hero.svelte';
	import Marquee from '$lib/components/Marquee.svelte';
	import ServicesBento from '$lib/components/ServicesBento.svelte';
	import Footer from '$lib/components/Footer.svelte';
</script>

<!-- The main wrapper defining the base themes, text colors, and font families -->
<main class="relative min-h-screen bg-neutral-950 text-slate-50 font-sans selection:bg-cyan-500 selection:text-neutral-950 overflow-hidden">
	
	<!-- Mount the components in order -->
	<AmbientBackground />
	<Navbar />
	<Hero />
	<Marquee />
	<ServicesBento />
	<Footer />

</main>

<style>
	/* Ensures anchor links (#services) scroll smoothly instead of jumping */
	:global(html) {
		scroll-behavior: smooth;
		background-color: #0a0a0a; /* Fallback matching tailwind neutral-950 */
	}
</style>