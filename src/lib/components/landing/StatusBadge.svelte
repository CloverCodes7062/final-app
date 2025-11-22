<script lang="ts">
	let { text = 'SYSTEM ONLINE', delay = 0 }: { text?: string; delay?: number } = $props();
</script>

<div class="status-badge glass-futuristic animate-fade-in-scale" style="animation-delay: {delay}s;">
	<span class="status-indicator"></span>
	<span class="status-text">{text}</span>
</div>

<style>
	.status-badge {
		display: inline-flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.75rem 1.5rem;
		border-radius: 2rem;
		border: 1px solid rgba(138, 43, 226, 0.5);
	}

	.status-indicator {
		width: 10px;
		height: 10px;
		border-radius: 50%;
		background: var(--gradient-holographic);
		animation: pulse-glow 2s ease-in-out infinite;
		box-shadow: var(--glow-purple);
	}

	.status-text {
		font-size: 0.875rem;
		font-weight: 700;
		letter-spacing: 0.2em;
		color: rgba(255, 255, 255, 0.9);
	}
</style>
