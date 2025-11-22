<script lang="ts">
	import { onMount } from 'svelte';
	import ParticleSystem from '$lib/components/landing/ParticleSystem.svelte';
	import FloatingShapes from '$lib/components/landing/FloatingShapes.svelte';
	import StatusBadge from '$lib/components/landing/StatusBadge.svelte';
	import FeatureCard from '$lib/components/landing/FeatureCard.svelte';
	import HolographicDivider from '$lib/components/landing/HolographicDivider.svelte';

	let mounted = false;
	let mouseX = 0;
	let mouseY = 0;

	onMount(() => {
		mounted = true;

		const handleMouseMove = (e: MouseEvent) => {
			mouseX = (e.clientX / window.innerWidth - 0.5) * 2;
			mouseY = (e.clientY / window.innerHeight - 0.5) * 2;
		};

		window.addEventListener('mousemove', handleMouseMove);

		return () => {
			window.removeEventListener('mousemove', handleMouseMove);
		};
	});
</script>

<svelte:head>
	<title>Final App - The Ultimate Solution</title>
	<meta
		name="description"
		content="Experience the future with Final App - the definitive platform that ends your search."
	/>
</svelte:head>

<div class="futuristic-page">
	<!-- Animated Grid Background -->
	<div class="grid-background"></div>

	<!-- Particle System -->
	<ParticleSystem count={50} />

	<!-- Floating Geometric Shapes -->
	<FloatingShapes {mouseX} {mouseY} />

	<!-- Hero Section -->
	<section class="hero-futuristic perspective-container">
		<div class="container">
			<div class="hero-content-3d" class:visible={mounted}>
				<!-- Status Badge -->
				<StatusBadge text="SYSTEM ONLINE" />

				<!-- Main Title -->
				<h1 class="hero-title-futuristic">
					<span class="title-line animate-fade-in-scale">THE</span>
					<span
						class="title-main holographic-text animate-fade-in-scale"
						style="animation-delay: 0.2s;"
					>
						FINAL APP
					</span>
				</h1>

				<!-- Subtitle -->
				<p class="hero-subtitle-futuristic animate-fade-in-scale" style="animation-delay: 0.6s;">
					Beyond innovation. Beyond imagination. This is where your journey ends—
					<br />
					<span class="holographic-text">because you've found everything you need.</span>
				</p>

				<!-- CTA Buttons -->
				<div class="cta-group animate-fade-in-scale" style="animation-delay: 0.8s;">
					<button class="btn-futuristic btn-primary-glow">
						<span class="btn-content">
							<span class="btn-icon">⚡</span>
							<span>Launch Experience</span>
						</span>
					</button>
					<button class="btn-futuristic btn-secondary-glow glass-futuristic">
						<span class="btn-content">
							<span class="btn-icon">🔮</span>
							<span>Explore Features</span>
						</span>
					</button>
				</div>

				<!-- Holographic Divider -->
				<HolographicDivider width="200px" delay={1} />
			</div>
		</div>
	</section>

	<!-- Features Section -->
	<section class="features-futuristic">
		<div class="container">
			<!-- Section Title -->
			<h2 class="section-title animate-fade-in-scale">
				<span class="holographic-text">NEXT-GENERATION CAPABILITIES</span>
			</h2>

			<div class="features-grid-futuristic">
				<!-- Feature Card 1: Quantum Processing -->
				<FeatureCard
					title="Quantum Processing"
					description="Harness next-gen computational power that processes your needs at the speed of thought."
					statValue="∞"
					statLabel="Speed"
					glowClass="neon-glow-purple"
					delay={0}
				>
					{#snippet icon()}
						<svg
							width="40"
							height="40"
							viewBox="0 0 24 24"
							fill="none"
							xmlns="http://www.w3.org/2000/svg"
						>
							<path
								d="M13 2L3 14H12L11 22L21 10H12L13 2Z"
								stroke="url(#gradient1)"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
							<defs>
								<linearGradient id="gradient1" x1="3" y1="2" x2="21" y2="22">
									<stop offset="0%" stop-color="#8B5CF6" />
									<stop offset="100%" stop-color="#EC4899" />
								</linearGradient>
							</defs>
						</svg>
					{/snippet}
				</FeatureCard>

				<!-- Feature Card 2: Neural Integration -->
				<FeatureCard
					title="Neural Integration"
					description="Seamlessly connects with your workflow through AI-powered adaptive intelligence."
					statValue="100%"
					statLabel="Accuracy"
					glowClass="neon-glow-cyan"
					delay={0.2}
				>
					{#snippet icon()}
						<svg
							width="40"
							height="40"
							viewBox="0 0 24 24"
							fill="none"
							xmlns="http://www.w3.org/2000/svg"
						>
							<path
								d="M12 2L2 7L12 12L22 7L12 2Z"
								stroke="url(#gradient2)"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
							<path
								d="M2 17L12 22L22 17"
								stroke="url(#gradient2)"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
							<path
								d="M2 12L12 17L22 12"
								stroke="url(#gradient2)"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
							<defs>
								<linearGradient id="gradient2" x1="2" y1="2" x2="22" y2="22">
									<stop offset="0%" stop-color="#06B6D4" />
									<stop offset="100%" stop-color="#8B5CF6" />
								</linearGradient>
							</defs>
						</svg>
					{/snippet}
				</FeatureCard>

				<!-- Feature Card 3: Eternal Uptime -->
				<FeatureCard
					title="Eternal Uptime"
					description="Built on quantum-stable infrastructure that transcends traditional reliability metrics."
					statValue="99.99%"
					statLabel="Available"
					glowClass="neon-glow-pink"
					delay={0.4}
				>
					{#snippet icon()}
						<svg
							width="40"
							height="40"
							viewBox="0 0 24 24"
							fill="none"
							xmlns="http://www.w3.org/2000/svg"
						>
							<circle cx="12" cy="12" r="10" stroke="url(#gradient3)" stroke-width="2" />
							<path
								d="M12 6V12L16 14"
								stroke="url(#gradient3)"
								stroke-width="2"
								stroke-linecap="round"
							/>
							<defs>
								<linearGradient id="gradient3" x1="2" y1="2" x2="22" y2="22">
									<stop offset="0%" stop-color="#EC4899" />
									<stop offset="100%" stop-color="#10B981" />
								</linearGradient>
							</defs>
						</svg>
					{/snippet}
				</FeatureCard>
			</div>
		</div>
	</section>
</div>

<style>
	.futuristic-page {
		position: relative;
		min-height: 100vh;
		overflow: hidden;
		background: radial-gradient(ellipse at top, hsl(240, 30%, 12%) 0%, var(--color-void) 50%);
	}

	.grid-background {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		background-image:
			linear-gradient(rgba(138, 43, 226, 0.1) 1px, transparent 1px),
			linear-gradient(90deg, rgba(138, 43, 226, 0.1) 1px, transparent 1px);
		background-size: 50px 50px;
		animation: grid-move 20s linear infinite;
		z-index: 0;
		opacity: 0.3;
	}

	.container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 0 2rem;
		position: relative;
		z-index: 2;
	}

	/* Hero Section */
	.hero-futuristic {
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		text-align: center;
		padding: 2rem 0;
	}

	.hero-content-3d {
		opacity: 0;
		transition: opacity 0.6s ease;
		transform-style: preserve-3d;
	}

	.hero-content-3d.visible {
		opacity: 1;
	}

	.hero-title-futuristic {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		margin-bottom: 2rem;
		margin-top: 3rem;
	}

	.title-line {
		font-size: clamp(1.5rem, 4vw, 2.5rem);
		font-weight: 300;
		letter-spacing: 0.3em;
		color: rgba(255, 255, 255, 0.6);
		text-transform: uppercase;
	}

	.title-main {
		font-size: clamp(3rem, 12vw, 8rem);
		font-weight: 900;
		letter-spacing: 0.05em;
		line-height: 0.9;
		text-transform: uppercase;
		margin: 1rem 0;
	}

	.hero-subtitle-futuristic {
		font-size: clamp(1rem, 2.5vw, 1.5rem);
		line-height: 1.8;
		color: rgba(255, 255, 255, 0.7);
		max-width: 800px;
		margin: 0 auto 3rem;
		font-weight: 300;
	}

	.cta-group {
		display: flex;
		gap: 1.5rem;
		justify-content: center;
		flex-wrap: wrap;
		margin-bottom: 4rem;
	}

	.btn-futuristic {
		position: relative;
		padding: 1.25rem 2.5rem;
		border: none;
		background: transparent;
		cursor: pointer;
		font-family: inherit;
		font-size: 1rem;
		font-weight: 600;
		letter-spacing: 0.05em;
		text-transform: uppercase;
		overflow: hidden;
		transition: all 0.3s ease;
	}

	.btn-content {
		position: relative;
		z-index: 2;
		display: flex;
		align-items: center;
		gap: 0.75rem;
		color: white;
	}

	.btn-icon {
		font-size: 1.25rem;
	}

	.btn-primary-glow {
		background: var(--gradient-neon);
		border-radius: 0.75rem;
		box-shadow: var(--glow-purple);
	}

	.btn-primary-glow:hover {
		transform: translateY(-3px) scale(1.05);
		box-shadow:
			var(--glow-purple),
			0 20px 60px rgba(138, 43, 226, 0.4);
	}

	.btn-secondary-glow {
		border-radius: 0.75rem;
		border: 1px solid rgba(255, 255, 255, 0.2);
	}

	.btn-secondary-glow:hover {
		transform: translateY(-3px);
		border-color: rgba(138, 43, 226, 0.8);
		box-shadow: var(--glow-purple);
	}

	/* Features Section */
	.features-futuristic {
		padding: 8rem 0;
		position: relative;
	}

	.section-title {
		text-align: center;
		font-size: clamp(2rem, 5vw, 3.5rem);
		font-weight: 800;
		letter-spacing: 0.1em;
		margin-bottom: 5rem;
		text-transform: uppercase;
	}

	.features-grid-futuristic {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
		gap: 2.5rem;
	}

	/* Responsive */
	@media (max-width: 768px) {
		.features-grid-futuristic {
			grid-template-columns: 1fr;
		}

		.cta-group {
			flex-direction: column;
			align-items: stretch;
		}

		.btn-futuristic {
			width: 100%;
			justify-content: center;
		}
	}
</style>
