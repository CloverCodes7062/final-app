<script lang="ts">
	interface Particle {
		id: number;
		x: number;
		y: number;
		size: number;
		duration: number;
		delay: number;
	}

	let { count = 50 }: { count?: number } = $props();

	const particles: Particle[] = Array.from({ length: count }, (_, i) => ({
		id: i,
		x: Math.random() * 100,
		y: Math.random() * 100,
		size: Math.random() * 3 + 1,
		duration: Math.random() * 10 + 10,
		delay: Math.random() * 5
	}));
</script>

<div class="particle-system">
	{#each particles as particle}
		<div
			class="particle"
			style="
				left: {particle.x}%;
				top: {particle.y}%;
				width: {particle.size}px;
				height: {particle.size}px;
				animation-duration: {particle.duration}s;
				animation-delay: {particle.delay}s;
			"
		></div>
	{/each}
</div>

<style>
	.particle-system {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		pointer-events: none;
		z-index: 1;
	}

	.particle {
		position: absolute;
		background: radial-gradient(circle, rgba(138, 43, 226, 0.8) 0%, transparent 70%);
		border-radius: 50%;
		animation: particle-float 20s ease-in-out infinite;
		--tx: calc((Math.random() - 0.5) * 100px);
		--ty: calc((Math.random() - 0.5) * 100px);
	}
</style>
