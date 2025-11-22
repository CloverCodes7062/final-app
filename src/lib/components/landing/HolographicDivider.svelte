<script lang="ts">
	let { width = '200px', delay = 0 }: { width?: string; delay?: number } = $props();
</script>

<div
	class="holographic-divider animate-fade-in-scale"
	style="width: {width}; animation-delay: {delay}s;"
></div>

<style>
	.holographic-divider {
		height: 3px;
		margin: 0 auto;
		background: var(--gradient-holographic);
		background-size: 200% 200%;
		animation: holographic-shift 4s ease infinite;
		border-radius: 2px;
		box-shadow: var(--glow-purple);
	}
</style>
