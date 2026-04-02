<script lang="ts">
	import { onMount } from 'svelte';

	// Scroll-based parallax for the background elements
	let scrollY = $state(0);
</script>

<svelte:window bind:scrollY />

<div class="fixed inset-0 z-0 overflow-hidden pointer-events-none bg-neutral-950">
	<!-- High-End Film Grain Overlay (Prevents Banding & adds texture) -->
	<div class="absolute inset-0 z-[5] opacity-[0.03] mix-blend-overlay pointer-events-none">
		<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
			<filter id="noiseFilter">
				<feTurbulence type="fractalNoise" baseFrequency="0.65" numOctaves="3" stitchTiles="stitch" />
			</filter>
			<rect width="100%" height="100%" filter="url(#noiseFilter)" />
		</svg>
	</div>

	<!-- Layer 1: The "Cyan" Fluidity -->
	<div 
		class="absolute top-[-10%] left-[-10%] w-[80vw] h-[80vh] bg-cyan-500/10 rounded-full blur-[120px] mix-blend-screen animate-float-slow"
		style="transform: translateY({scrollY * 0.1}px)"
	></div>

	<!-- Layer 2: The "Magenta" Pulse -->
	<div 
		class="absolute bottom-[-10%] right-[-5%] w-[70vw] h-[70vh] bg-fuchsia-600/10 rounded-full blur-[140px] mix-blend-screen animate-float-medium"
		style="transform: translateY({scrollY * -0.05}px)"
	></div>

	<!-- Layer 3: The "Yellow" Accent -->
	<div 
		class="absolute top-[20%] right-[10%] w-[40vw] h-[40vh] bg-yellow-400/5 rounded-full blur-[100px] mix-blend-screen animate-float-fast"
		style="transform: translate({scrollY * 0.02}px, {scrollY * 0.05}px)"
	></div>

	<!-- Layer 4: Deep Atmosphere Mesh -->
	<div class="absolute inset-0 bg-[radial-gradient(circle_at_50%_50%,transparent_0%,rgba(10,10,10,1)_80%)] z-[2]"></div>

	<!-- Floating Micro-Particles -->
	<div class="absolute inset-0 z-[3]">
		{#each Array(15) as _, i}
			<div 
				class="particle absolute rounded-full bg-white/20 blur-[1px]"
				style="
					width: {Math.random() * 4 + 1}px;
					height: {Math.random() * 4 + 1}px;
					top: {Math.random() * 100}%;
					left: {Math.random() * 100}%;
					animation-duration: {Math.random() * 20 + 10}s;
					animation-delay: {Math.random() * -20}s;
				"
			></div>
		{/each}
	</div>
</div>

<style>
	/* Ultra-smooth floating animations */
	@keyframes float-slow {
		0%, 100% { transform: translate(0, 0) scale(1); }
		33% { transform: translate(5%, 7%) scale(1.1); }
		66% { transform: translate(-3%, 4%) scale(0.95); }
	}

	@keyframes float-medium {
		0%, 100% { transform: translate(0, 0) scale(1); }
		50% { transform: translate(-8%, -5%) scale(1.05); }
	}

	@keyframes float-fast {
		0%, 100% { transform: translate(0, 0); }
		50% { transform: translate(10%, -10%); }
	}

	@keyframes particle-drift {
		0% { transform: translate(0, 0) rotate(0deg); opacity: 0; }
		10% { opacity: 0.5; }
		90% { opacity: 0.5; }
		100% { transform: translate(100px, -100px) rotate(360deg); opacity: 0; }
	}

	.animate-float-slow { animation: float-slow 25s ease-in-out infinite; }
	.animate-float-medium { animation: float-medium 18s ease-in-out infinite; }
	.animate-float-fast { animation: float-fast 12s ease-in-out infinite; }

	.particle {
		animation: particle-drift linear infinite;
	}

	/* Force GPU acceleration for smooth blurs */
	div {
		will-change: transform, opacity;
		backface-visibility: hidden;
	}
</style>