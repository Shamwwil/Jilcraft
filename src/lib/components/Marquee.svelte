<script lang="ts">
	// Data scoped exclusively to the marquee component
	const allServices = [
		"Invitation Cards", "Posters & Flyers", "Program Booklets", 
		"Receipt Books", "Invoice Books", "T-Shirt Printing", 
		"Tags", "Book Printing", "Book Binding", 
		"General Printing", "Photocopying", "Scanning", "Online Services"
	];
</script>

<section class="relative z-10 py-10 border-y border-white/5 bg-neutral-900/30 backdrop-blur-sm overflow-hidden flex items-center">
	<!-- Gradient Masks for smooth fading on edges -->
	<div class="absolute left-0 w-32 h-full bg-gradient-to-r from-neutral-950 to-transparent z-10 pointer-events-none"></div>
	<div class="absolute right-0 w-32 h-full bg-gradient-to-l from-neutral-950 to-transparent z-10 pointer-events-none"></div>
	
	<div class="marquee-container flex gap-8 whitespace-nowrap">
		<!-- Duplicate array twice for seamless looping -->
		{#each [1, 2] as _}
			<div class="flex gap-8 items-center marquee-content">
				{#each allServices as service}
					<span class="text-2xl font-black text-neutral-700 uppercase tracking-wider hover:text-cyan-400 transition-colors cursor-default">
						{service}
					</span>
					<span class="w-2 h-2 rounded-full bg-fuchsia-500/50"></span>
				{/each}
			</div>
		{/each}
	</div>
</section>

<style>
	.marquee-container {
		display: flex;
		width: max-content;
		animation: scroll 40s linear infinite;
	}
	
	.marquee-container:hover {
		animation-play-state: paused;
	}

	@keyframes scroll {
		0% {
			transform: translateX(0);
		}
		100% {
			transform: translateX(-50%);
		}
	}
</style>