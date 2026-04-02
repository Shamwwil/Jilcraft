<script lang="ts">
	import { onMount } from 'svelte';
	import { fade, fly } from 'svelte/transition';
	import { spring } from 'svelte/motion';

	let visible = $state(false);
	let mouseX = $state(0);
	let mouseY = $state(0);

	// Physics for interactive elements
	let btnX = spring(0, { stiffness: 0.1, damping: 0.25 });
	let btnY = spring(0, { stiffness: 0.1, damping: 0.25 });
	
	// Parallax layers
	let layer1 = $derived({ x: mouseX * 0.02, y: mouseY * 0.02 });
	let layer2 = $derived({ x: mouseX * -0.04, y: mouseY * -0.04 });

	function handleMouseMove(e: MouseEvent) {
		const { clientX, clientY } = e;
		mouseX = (clientX / window.innerWidth - 0.5) * 100;
		mouseY = (clientY / window.innerHeight - 0.5) * 100;
	}

	function handleBtnMove(e: MouseEvent) {
		const rect = (e.currentTarget as HTMLElement).getBoundingClientRect();
		const x = e.clientX - (rect.left + rect.width / 2);
		const y = e.clientY - (rect.top + rect.height / 2);
		btnX.set(x * 0.3);
		btnY.set(y * 0.3);
	}

	onMount(() => {
		visible = true;
	});
</script>

<section 
	onmousemove={handleMouseMove}
	class="relative min-h-screen flex flex-col items-center justify-center px-6 overflow-hidden pt-24 pb-12 bg-neutral-950"
>
	<!-- Floating Imagery Gallery (The "Lively" Factor) -->
	<div class="absolute inset-0 z-0 pointer-events-none overflow-hidden">
		<!-- Image 1: High-end Print Mockup (Top Left) -->
		<div 
			class="absolute top-[15%] left-[5%] w-48 h-64 md:w-64 md:h-80 rounded-3xl overflow-hidden border border-white/10 shadow-2xl opacity-40 hover:opacity-100 transition-opacity duration-700 -rotate-12"
			style="transform: translate({layer1.x}px, {layer1.y}px) rotate(-12deg);"
		>
			<img src="https://images.unsplash.com/photo-1586075010473-c4666bb8947c?auto=format&fit=crop&q=80&w=600" alt="Print Sample" class="w-full h-full object-cover" />
			<div class="absolute inset-0 bg-gradient-to-t from-neutral-950/80 to-transparent"></div>
		</div>

		<!-- Image 2: Apparel Mockup (Bottom Right) -->
		<div 
			class="absolute bottom-[10%] right-[8%] w-56 h-56 md:w-72 md:h-72 rounded-[3rem] overflow-hidden border border-white/10 shadow-2xl opacity-30 hover:opacity-100 transition-opacity duration-700 rotate-6"
			style="transform: translate({layer2.x}px, {layer2.y}px) rotate(6deg);"
		>
			<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&q=80&w=600" alt="Apparel Design" class="w-full h-full object-cover" />
			<div class="absolute inset-0 bg-gradient-to-tr from-fuchsia-500/20 to-transparent"></div>
		</div>

		<!-- Image 3: Branding/Logo (Top Right) -->
		<div 
			class="absolute top-[20%] right-[12%] w-40 h-40 rounded-full overflow-hidden border border-white/20 shadow-2xl opacity-20 blur-[1px]"
			style="transform: translate({layer1.x * 1.5}px, {layer1.y * 1.5}px);"
		>
			<img src="https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&fit=crop&q=80&w=600" alt="Branding" class="w-full h-full object-cover" />
		</div>
	</div>

	<!-- Main Content Content -->
	<div 
		class="relative z-10 w-full max-w-5xl mx-auto flex flex-col items-center text-center"
		style="transform: perspective(1000px) rotateX({mouseY * -0.02}deg) rotateY({mouseX * 0.02}deg)"
	>
		{#if visible}
			<!-- Premium Badge -->
			<div 
				transition:fly={{ y: 20, duration: 800 }}
				class="mb-8 px-5 py-1.5 rounded-full bg-white/5 border border-white/10 backdrop-blur-xl flex items-center gap-2.5"
			>
				<div class="flex gap-1">
					<div class="w-1.5 h-1.5 rounded-full bg-cyan-400"></div>
					<div class="w-1.5 h-1.5 rounded-full bg-fuchsia-500"></div>
					<div class="w-1.5 h-1.5 rounded-full bg-yellow-400"></div>
				</div>
				<span class="text-[10px] font-black tracking-[0.4em] uppercase text-neutral-400">Premium Printing Studio</span>
			</div>

			<!-- Heading System -->
			<div class="relative mb-8">
				<h1 class="flex flex-col items-center">
					<span 
						transition:fly={{ y: 40, duration: 800, delay: 100 }}
						class="text-5xl md:text-8xl font-black tracking-tighter text-white leading-[0.85]"
					>
						WE BRING YOUR
					</span>
					<span 
						transition:fly={{ y: 40, duration: 800, delay: 200 }}
						class="relative text-6xl md:text-[9vw] font-black tracking-tighter leading-[0.85] italic text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-fuchsia-500 to-yellow-400 py-2"
					>
						BIG IDEAS
						<svg class="absolute -bottom-2 left-0 w-full h-4 text-cyan-500/30" viewBox="0 0 100 10" preserveAspectRatio="none">
							<path d="M0 5 Q 25 0, 50 5 T 100 5" fill="none" stroke="currentColor" stroke-width="2" />
						</svg>
					</span>
					<span 
						transition:fly={{ y: 40, duration: 800, delay: 300 }}
						class="text-5xl md:text-8xl font-black tracking-tighter text-white leading-[0.85]"
					>
						TO LIFE.
					</span>
				</h1>
			</div>

			<!-- Localized Copy -->
			<p 
				transition:fade={{ duration: 1000, delay: 500 }}
				class="max-w-2xl text-neutral-400 text-lg md:text-xl font-medium leading-relaxed mb-10"
			>
				From sharp logos to high-quality banners, flyers, and custom apparel. 
				We deliver top-tier designs that make your brand stand out on every street in town.
			</p>

			<!-- Interactive CTA -->
			<div class="flex flex-wrap justify-center gap-5">
				<button 
					onmousemove={handleBtnMove}
					onmouseleave={() => { btnX.set(0); btnY.set(0); }}
					style="transform: translate({$btnX}px, {$btnY}px)"
					class="group relative px-10 py-5 bg-white rounded-2xl overflow-hidden transition-all active:scale-95"
				>
					<div class="absolute inset-0 bg-gradient-to-r from-cyan-500 to-fuchsia-600 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
					<span class="relative z-10 text-neutral-950 group-hover:text-white font-black text-sm uppercase tracking-widest flex items-center gap-3">
						Get a Quote
						<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="group-hover:translate-x-1 transition-transform"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
					</span>
				</button>

				<a 
					href="#services" 
					class="group px-10 py-5 rounded-2xl border border-white/10 bg-white/5 backdrop-blur-md text-white font-black text-sm uppercase tracking-widest hover:bg-white/10 hover:border-white/20 transition-all flex items-center gap-3"
				>
					Our Services
					<div class="w-1.5 h-1.5 rounded-full bg-cyan-400 animate-pulse"></div>
				</a>
			</div>
		{/if}
	</div>

	<!-- Scroll Down Hint -->
	<div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-4">
		<span class="text-[10px] font-bold text-neutral-600 uppercase tracking-[0.5em] rotate-90 origin-left translate-x-2">Scroll</span>
		<div class="w-px h-16 bg-gradient-to-b from-cyan-500 via-fuchsia-500 to-transparent"></div>
	</div>
</section>

<style>
	:global(body) {
		background-color: #0a0a0a;
	}
	
	h1 {
		text-shadow: 0 10px 30px rgba(0,0,0,0.5);
	}
</style>