<script lang="ts">
	import { fade, fly } from 'svelte/transition';

	const services = [
		{
			title: 'Graphic Design',
			category: 'Branding & Identity',
			description: 'We don’t just draw; we engineer visual identities. From logos to complete brand guidelines that command respect.',
			image: 'https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&fit=crop&q=80&w=800',
			colSpan: 'md:col-span-2',
			accent: 'cyan'
		},
		{
			title: 'Apparel & Tags',
			category: 'Custom Production',
			description: 'Premium T-shirt prints and custom neck tags for your clothing line.',
			image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&q=80&w=800',
			colSpan: 'md:col-span-1',
			accent: 'fuchsia'
		},
		{
			title: 'Event Graphics',
			category: 'Flyers & Posters',
			description: 'Loud, bold, and high-quality prints for your events and programs.',
			image: 'https://images.unsplash.com/photo-1586075010473-c4666bb8947c?auto=format&fit=crop&q=80&w=800',
			colSpan: 'md:col-span-1',
			accent: 'yellow'
		},
		{
			title: 'Corporate Prints',
			category: 'Books & Stationery',
			description: 'Professional receipt books, invoice books, and program booklets tailored for businesses.',
			image: 'https://images.unsplash.com/photo-1517842645767-c639042777db?auto=format&fit=crop&q=80&w=800',
			colSpan: 'md:col-span-2',
			accent: 'blue'
		}
	];

	// Tilt Effect Logic
	function handleTilt(e: MouseEvent) {
		const card = e.currentTarget as HTMLElement;
		const rect = card.getBoundingClientRect();
		const x = e.clientX - rect.left;
		const y = e.clientY - rect.top;
		
		const centerX = rect.width / 2;
		const centerY = rect.height / 2;
		
		const rotateX = (y - centerY) / 20;
		const rotateY = (centerX - x) / 20;
		
		card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale3d(1.02, 1.02, 1.02)`;
	}

	function resetTilt(e: MouseEvent) {
		const card = e.currentTarget as HTMLElement;
		card.style.transform = `perspective(1000px) rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)`;
	}
</script>

<section id="services" class="relative py-32 px-6 overflow-hidden">
	<!-- Background Accents -->
	<div class="absolute top-0 left-1/4 w-px h-full bg-gradient-to-b from-transparent via-white/5 to-transparent"></div>
	<div class="absolute top-0 right-1/4 w-px h-full bg-gradient-to-b from-transparent via-white/5 to-transparent"></div>

	<div class="max-w-7xl mx-auto relative z-10">
		<!-- Section Header -->
		<div class="flex flex-col md:flex-row md:items-end justify-between mb-20 gap-8">
			<div class="max-w-2xl">
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/5 border border-white/10 mb-6">
					<div class="w-1.5 h-1.5 rounded-full bg-cyan-500 animate-pulse"></div>
					<span class="text-[10px] font-black uppercase tracking-[0.3em] text-neutral-500">Service Suite</span>
				</div>
				<h2 class="text-5xl md:text-7xl font-black text-white tracking-tighter leading-[0.9]">
					OUR <span class="text-neutral-600">PRODUCTION</span> <br/> CAPABILITIES.
				</h2>
			</div>
			<p class="text-neutral-400 text-lg max-w-sm font-medium">
				From digital concepts to physical products, we handle every stage of the creative process.
			</p>
		</div>

		<!-- Bento Grid -->
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
			{#each services as service}
				<div 
					onmousemove={handleTilt}
					onmouseleave={resetTilt}
					class="group relative h-[450px] rounded-[2.5rem] overflow-hidden bg-neutral-900 border border-white/5 transition-all duration-500 ease-out {service.colSpan}"
				>
					<!-- Background Image with Parallax & Filter -->
					<div class="absolute inset-0 z-0 transition-transform duration-700 group-hover:scale-110">
						<img 
							src={service.image} 
							alt={service.title} 
							class="w-full h-full object-cover opacity-40 grayscale group-hover:grayscale-0 transition-all duration-700" 
						/>
						<div class="absolute inset-0 bg-neutral-950/60 group-hover:bg-neutral-950/20 transition-colors duration-500"></div>
						<!-- Dynamic Color Overlay based on Accent -->
						<div class="absolute inset-0 opacity-0 group-hover:opacity-30 transition-opacity duration-500 
							{service.accent === 'cyan' ? 'bg-cyan-500' : ''}
							{service.accent === 'fuchsia' ? 'bg-fuchsia-500' : ''}
							{service.accent === 'yellow' ? 'bg-yellow-400' : ''}
							{service.accent === 'blue' ? 'bg-blue-500' : ''}"
						></div>
					</div>

					<!-- Glassmorphism Content Card -->
					<div class="absolute inset-x-4 bottom-4 z-10 p-8 rounded-[2rem] bg-black/40 backdrop-blur-md border border-white/10 transition-all duration-500 group-hover:translate-y-[-10px] group-hover:bg-black/60">
						<div class="flex flex-col h-full">
							<div class="flex justify-between items-start mb-4">
								<div>
									<span class="text-[10px] font-black uppercase tracking-widest text-cyan-400 mb-1 block">
										{service.category}
									</span>
									<h3 class="text-3xl font-black text-white tracking-tighter">
										{service.title}
									</h3>
								</div>
								
								<!-- Interaction Icon -->
								<div class="w-12 h-12 rounded-full bg-white/5 border border-white/10 flex items-center justify-center group-hover:bg-white group-hover:rotate-45 transition-all duration-500">
									<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" class="text-white group-hover:text-black transition-colors">
										<path d="M7 17l10-10M7 7h10v10" />
									</svg>
								</div>
							</div>
							
							<p class="text-neutral-400 text-sm font-medium leading-relaxed max-w-[80%] opacity-0 group-hover:opacity-100 transition-all duration-500 translate-y-4 group-hover:translate-y-0">
								{service.description}
							</p>
						</div>
					</div>

					<!-- CMYK Corner Detail -->
					<div class="absolute top-6 right-6 flex gap-1.5 opacity-30 group-hover:opacity-100 transition-opacity">
						<div class="w-2 h-2 rounded-full bg-cyan-500"></div>
						<div class="w-2 h-2 rounded-full bg-fuchsia-500"></div>
						<div class="w-2 h-2 rounded-full bg-yellow-400"></div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<style>
	/* Ensures smooth hardware acceleration for the tilt effect */
	div {
		will-change: transform;
		transform-style: preserve-3d;
	}
</style>