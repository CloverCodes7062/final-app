<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		title,
		description,
		icon,
		statValue,
		statLabel,
		glowClass = 'neon-glow-purple',
		delay = 0
	}: {
		title: string;
		description: string;
		icon: Snippet;
		statValue: string;
		statLabel: string;
		glowClass?: string;
		delay?: number;
	} = $props();
</script>

<div
	class="feature-card-futuristic glass-futuristic animate-fade-in-scale"
	style="animation-delay: {delay}s;"
>
	<div class="feature-corner feature-corner-tl"></div>
	<div class="feature-corner feature-corner-tr"></div>
	<div class="feature-corner feature-corner-bl"></div>
	<div class="feature-corner feature-corner-br"></div>

	<div class="feature-icon-futuristic {glowClass}">
		{@render icon()}
	</div>

	<h3 class="feature-title">{title}</h3>
	<p class="feature-description">{description}</p>

	<div class="feature-stats">
		<div class="stat">
			<span class="stat-value holographic-text">{statValue}</span>
			<span class="stat-label">{statLabel}</span>
		</div>
	</div>
</div>

<style>
	.feature-card-futuristic {
		position: relative;
		padding: 3rem 2rem;
		border-radius: 1rem;
		transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
		opacity: 0;
		border: 1px solid rgba(138, 43, 226, 0.3);
	}

	.feature-card-futuristic:hover {
		transform: translateY(-10px) scale(1.02);
		border-color: rgba(138, 43, 226, 0.8);
		box-shadow:
			var(--glow-purple),
			0 30px 80px rgba(0, 0, 0, 0.6);
	}

	.feature-corner {
		position: absolute;
		width: 20px;
		height: 20px;
		border: 2px solid rgba(138, 43, 226, 0.6);
	}

	.feature-corner-tl {
		top: -1px;
		left: -1px;
		border-right: none;
		border-bottom: none;
	}

	.feature-corner-tr {
		top: -1px;
		right: -1px;
		border-left: none;
		border-bottom: none;
	}

	.feature-corner-bl {
		bottom: -1px;
		left: -1px;
		border-right: none;
		border-top: none;
	}

	.feature-corner-br {
		bottom: -1px;
		right: -1px;
		border-left: none;
		border-top: none;
	}

	.feature-icon-futuristic {
		width: 80px;
		height: 80px;
		margin: 0 auto 2rem;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 1rem;
		background: rgba(138, 43, 226, 0.1);
		border: 1px solid rgba(138, 43, 226, 0.3);
		transition: all 0.3s ease;
	}

	.feature-card-futuristic:hover .feature-icon-futuristic {
		transform: scale(1.1) rotateY(10deg);
	}

	.feature-title {
		font-size: 1.75rem;
		font-weight: 700;
		margin-bottom: 1rem;
		text-align: center;
		letter-spacing: 0.05em;
	}

	.feature-description {
		color: rgba(255, 255, 255, 0.7);
		line-height: 1.8;
		text-align: center;
		margin-bottom: 2rem;
		font-size: 1rem;
	}

	.feature-stats {
		display: flex;
		justify-content: center;
		gap: 2rem;
		padding-top: 1.5rem;
		border-top: 1px solid rgba(255, 255, 255, 0.1);
	}

	.stat {
		text-align: center;
	}

	.stat-value {
		display: block;
		font-size: 2rem;
		font-weight: 900;
		margin-bottom: 0.25rem;
	}

	.stat-label {
		font-size: 0.75rem;
		color: rgba(255, 255, 255, 0.5);
		text-transform: uppercase;
		letter-spacing: 0.1em;
	}
</style>
