<script lang="ts">
	import { onMount } from 'svelte';
	import { spring } from 'svelte/motion';
	import { fade, fly } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';

	// Svelte 5 Runes for elegant state management
	let scrollY = $state(0);
	let mouseX = $state(0);
	let mouseY = $state(0);
	let isScrolled = $derived(scrollY > 40);
	let hoveredIndex = $state(-1);
	let isMobileMenuOpen = $state(false);
	let activeDropdown = $state<string | null>(null);

	// Physics-based Spring for the "Liquid" Pill
	let pillX = spring(0, { stiffness: 0.12, damping: 0.28 });
	let pillWidth = spring(0, { stiffness: 0.12, damping: 0.28 });
	let pillOpacity = spring(0, { stiffness: 0.1, damping: 0.3 });

	const navItems = [
		{ 
			label: 'Design', 
			href: '#design',
			submenu: ['Logos & Branding', 'Social Media', 'Vector Tracing', 'Business Cards']
		},
		{ 
			label: 'Print', 
			href: '#print',
			submenu: ['Flyers & Posters', 'Program Booklets', 'Invoice Books', 'Receipts']
		},
		{ 
			label: 'Apparel', 
			href: '#apparel',
			submenu: ['T-Shirt Printing', 'Custom Tags', 'Corporate Wear']
		},
		{ label: 'General', href: '#services' },
		{ label: 'About', href: '#about' }
	];

	function handleGlobalMouseMove(e: MouseEvent) {
		mouseX = e.clientX;
		mouseY = e.clientY;
	}

	function handleMouseEnter(e: MouseEvent, index: number) {
		hoveredIndex = index;
		const target = e.currentTarget as HTMLElement;
		const rect = target.getBoundingClientRect();
		const parentRect = target.parentElement?.getBoundingClientRect() || { left: 0 };
		
		pillX.set(target.offsetLeft);
		pillWidth.set(target.offsetWidth);
		pillOpacity.set(1);
	}

	function handleMouseLeave() {
		hoveredIndex = -1;
		pillOpacity.set(0);
		activeDropdown = null;
	}

	onMount(() => {
		window.addEventListener('mousemove', handleGlobalMouseMove);
		return () => window.removeEventListener('mousemove', handleGlobalMouseMove);
	});
</script>

<svelte:window bind:scrollY />

<header 
	class="fixed top-0 left-0 w-full z-[100] transition-all duration-1000 ease-[cubic-bezier(0.16,1,0.3,1)]"
	class:pt-4={isScrolled}
	class:pt-10={!isScrolled}
>
	<nav class="max-w-7xl mx-auto px-4 sm:px-6">
		<div 
			class="relative flex items-center justify-between px-2 py-2 rounded-[2.5rem] transition-all duration-700
			{isScrolled 
				? 'bg-neutral-950/60 backdrop-blur-3xl border border-white/10 shadow-[0_30px_60px_-15px_rgba(0,0,0,0.7)]' 
				: 'bg-transparent border border-transparent'}"
		>
			<!-- Dynamic Spotlight Glow -->
			<div 
				class="absolute inset-0 rounded-[2.5rem] overflow-hidden pointer-events-none"
				style="--mx: {mouseX}px; --my: {mouseY}px;"
			>
				<div class="spotlight absolute w-96 h-96 bg-cyan-500/10 blur-[100px] rounded-full -translate-x-1/2 -translate-y-1/2 transition-opacity duration-500"
					style="left: var(--mx); top: var(--my); opacity: {hoveredIndex !== -1 ? 1 : 0}">
				</div>
			</div>

			<!-- Branding: JILO PRINTS -->
			<div class="flex items-center gap-4 relative z-10 pl-4">
				<a href="/" class="group/logo flex items-center gap-3">
					<div class="relative w-12 h-12">
						<div class="absolute inset-0 bg-gradient-to-tr from-cyan-400 via-fuchsia-500 to-yellow-400 rounded-2xl rotate-3 group-hover/logo:rotate-12 transition-transform duration-500 animate-gradient-slow shadow-[0_0_25px_rgba(6,182,212,0.4)]"></div>
						<div class="absolute inset-[2px] bg-neutral-950 rounded-[14px] flex items-center justify-center overflow-hidden">
							<span class="text-2xl font-black italic text-white group-hover/logo:scale-110 transition-transform duration-500">J</span>
							<div class="absolute inset-0 bg-gradient-to-t from-cyan-500/20 to-transparent opacity-0 group-hover/logo:opacity-100 transition-opacity"></div>
						</div>
					</div>
					<div class="flex flex-col">
						<span class="font-black text-xl tracking-tighter text-white leading-none">JILO <span class="text-neutral-400 font-medium">PRINTS</span></span>
						<span class="text-[9px] uppercase tracking-[0.3em] font-bold text-cyan-500/80 mt-1">Quality Guaranteed</span>
					</div>
				</a>
			</div>

			<!-- Desktop Menu Island -->
			<div 
				class="hidden lg:flex items-center relative p-1 bg-white/[0.03] border border-white/[0.05] rounded-full backdrop-blur-sm"
				onmouseleave={handleMouseLeave}
			>
				<!-- The "Liquid" Pill Navigation -->
				<div 
					class="absolute h-[calc(100%-8px)] top-[4px] bg-gradient-to-r from-white/10 to-white/[0.15] border border-white/20 rounded-full z-0 pointer-events-none transition-opacity duration-300"
					style="left: {$pillX}px; width: {$pillWidth}px; opacity: {$pillOpacity};"
				></div>

				{#each navItems as item, i}
					<div class="relative">
						<a 
							href={item.href}
							class="relative z-10 px-6 py-2.5 text-[13px] font-bold tracking-wide uppercase transition-all duration-500
							{hoveredIndex === i ? 'text-white' : 'text-neutral-400'}"
							onmouseenter={(e) => {
								handleMouseEnter(e, i);
								if (item.submenu) activeDropdown = item.label;
							}}
						>
							{item.label}
							{#if item.submenu}
								<span class="ml-1.5 text-[10px] inline-block transition-transform duration-300 {activeDropdown === item.label ? 'rotate-180 text-cyan-400' : 'opacity-40'}">
									<svg xmlns="http://www.w3.org/2000/svg" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"><path d="m6 9 6 6 6-6"/></svg>
								</span>
							{/if}
						</a>

						<!-- Ultra-Modern Submenu -->
						{#if item.submenu && activeDropdown === item.label}
							<div 
								transition:fly={{ y: 15, duration: 500, easing: cubicOut }}
								class="absolute top-full left-0 mt-5 w-72 bg-neutral-900/80 backdrop-blur-3xl border border-white/10 rounded-[2rem] p-5 shadow-[0_40px_80px_-20px_rgba(0,0,0,0.8)] z-[110]"
							>
								<div class="space-y-1">
									{#each item.submenu as sub}
										<a href="#services" class="group/sub flex items-center justify-between p-3.5 rounded-2xl hover:bg-white/5 transition-all duration-300">
											<span class="text-sm font-semibold text-neutral-400 group-hover/sub:text-white transition-colors">{sub}</span>
											<div class="w-7 h-7 rounded-full bg-white/5 flex items-center justify-center opacity-0 group-hover/sub:opacity-100 group-hover/sub:bg-cyan-500 transition-all duration-500 -translate-x-2 group-hover/sub:translate-x-0">
												<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="black" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
											</div>
										</a>
									{/each}
								</div>
								<!-- Submenu Accent -->
								<div class="mt-4 pt-4 border-t border-white/5 flex items-center justify-between">
									<span class="text-[10px] font-black uppercase text-neutral-500 tracking-widest">Jilo Series 01</span>
									<div class="flex gap-1">
										<div class="w-1 h-1 rounded-full bg-cyan-500"></div>
										<div class="w-1 h-1 rounded-full bg-fuchsia-500"></div>
										<div class="w-1 h-1 rounded-full bg-yellow-400"></div>
									</div>
								</div>
							</div>
						{/if}
					</div>
				{/each}
			</div>

			<!-- Interaction Group -->
			<div class="flex items-center gap-2 pr-2 relative z-10">
				<a 
					href="tel:0542462633" 
					class="hidden sm:flex items-center gap-3 pl-6 pr-2 py-2 rounded-full bg-white group hover:pr-6 transition-all duration-500 shadow-[0_0_40px_rgba(255,255,255,0.15)] active:scale-95"
				>
					<span class="text-neutral-950 font-black text-sm uppercase tracking-tight">Call Now</span>
					<div class="w-10 h-10 bg-neutral-950 rounded-full flex items-center justify-center group-hover:bg-cyan-500 transition-colors duration-500">
						<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
					</div>
				</a>

				<!-- Modern Hamburger -->
				<button 
					class="lg:hidden w-14 h-14 flex flex-col items-center justify-center gap-1.5 bg-white/5 hover:bg-white/10 border border-white/10 rounded-full transition-all active:scale-90"
					onclick={() => isMobileMenuOpen = !isMobileMenuOpen}
				>
					<div class="w-6 h-[2px] bg-white transition-all duration-500 {isMobileMenuOpen ? 'rotate-45 translate-y-2' : ''}"></div>
					<div class="w-6 h-[2px] bg-white transition-all duration-300 {isMobileMenuOpen ? 'opacity-0 scale-x-0' : ''}"></div>
					<div class="w-4 h-[2px] self-end mr-4 bg-white transition-all duration-500 {isMobileMenuOpen ? '-rotate-45 -translate-y-2 w-6 mr-0' : ''}"></div>
				</button>
			</div>
		</div>
	</nav>

	<!-- Fullscreen Mobile Experience -->
	{#if isMobileMenuOpen}
		<div 
			transition:fade={{ duration: 400 }}
			class="fixed inset-0 bg-neutral-950/98 backdrop-blur-3xl z-[90] flex flex-col p-10 overflow-hidden"
		>
			<!-- Generative Background for Mobile -->
			<div class="absolute inset-0 pointer-events-none opacity-20 overflow-hidden">
				<div class="absolute top-[-10%] left-[-10%] w-[100vw] h-[100vw] bg-cyan-500 blur-[150px] rounded-full animate-pulse-slow"></div>
				<div class="absolute bottom-[-10%] right-[-10%] w-[80vw] h-[80vw] bg-fuchsia-600 blur-[150px] rounded-full animate-pulse-slow" style="animation-delay: 2s"></div>
			</div>

			<div class="mt-20 flex flex-col gap-10 relative z-10">
				{#each navItems as item, i}
					<a 
						href={item.href}
						transition:fly={{ x: -30, delay: i * 80, duration: 600 }}
						class="group flex flex-col"
						onclick={() => isMobileMenuOpen = false}
					>
						<span class="text-[12px] font-black text-cyan-500 mb-1 opacity-0 group-hover:opacity-100 transition-opacity">0{i + 1}</span>
						<span class="text-5xl font-black text-white group-hover:italic transition-all">{item.label}</span>
					</a>
				{/each}
			</div>

			<div class="mt-auto relative z-10 pt-10 border-t border-white/10 flex flex-col gap-6">
				<div class="flex gap-4">
					<div class="w-12 h-12 rounded-2xl bg-white/5 border border-white/10 flex items-center justify-center">
						<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/></svg>
					</div>
					<div class="w-12 h-12 rounded-2xl bg-white/5 border border-white/10 flex items-center justify-center">
						<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 4s-.7 2.1-2 3.4c1.6 10-9.4 17.3-18 11.6 2.2.1 4.4-.6 6-2C3 15.5.5 9.6 3 5c2.2 2.6 5.6 4.1 9 4-.9-4.2 4-6.6 7-3.8 1.1 0 3-1.2 3-1.2z"/></svg>
					</div>
				</div>
				<p class="text-neutral-500 font-bold text-sm">© 2024 JILO PRINTS. ALL RIGHTS RESERVED.</p>
			</div>
		</div>
	{/if}
</header>

<style>
	/* Custom Gradient Animation */
	@keyframes gradient-slow {
		0% { background-position: 0% 50%; }
		50% { background-position: 100% 50%; }
		100% { background-position: 0% 50%; }
	}

	.animate-gradient-slow {
		background-size: 200% 200%;
		animation: gradient-slow 8s ease infinite;
	}

	@keyframes pulse-slow {
		0%, 100% { opacity: 0.1; transform: scale(1); }
		50% { opacity: 0.2; transform: scale(1.1); }
	}

	.animate-pulse-slow {
		animation: pulse-slow 10s ease-in-out infinite;
	}

	/* Prevent Text Selection during interaction */
	nav {
		user-select: none;
	}
</style>