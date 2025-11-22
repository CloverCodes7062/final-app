<script lang="ts">
	let { mouseX = 0, mouseY = 0 }: { mouseX?: number; mouseY?: number } = $props();
</script>

<div class="floating-shapes">
	<div class="shape shape-1" style="transform: translate({mouseX * 20}px, {mouseY * 20}px)"></div>
	<div class="shape shape-2" style="transform: translate({mouseX * -15}px, {mouseY * -15}px)"></div>
	<div class="shape shape-3" style="transform: translate({mouseX * 25}px, {mouseY * -20}px)"></div>
</div>

<style>
	.floating-shapes {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		pointer-events: none;
		z-index: 1;
	}

	.shape {
		position: absolute;
		border: 2px solid rgba(138, 43, 226, 0.3);
		transition: transform 0.3s ease-out;
	}

	.shape-1 {
		width: 300px;
		height: 300px;
		top: 10%;
		left: 10%;
		border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
		animation:
			rotate-slow 30s linear infinite,
			pulse-glow 4s ease-in-out infinite;
		background: radial-gradient(circle, rgba(138, 43, 226, 0.1) 0%, transparent 70%);
	}

	.shape-2 {
		width: 200px;
		height: 200px;
		top: 60%;
		right: 15%;
		clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
		animation:
			rotate-slow 25s linear infinite reverse,
			pulse-glow 3s ease-in-out infinite;
		background: radial-gradient(circle, rgba(0, 255, 255, 0.1) 0%, transparent 70%);
		border-color: rgba(0, 255, 255, 0.3);
	}

	.shape-3 {
		width: 250px;
		height: 250px;
		bottom: 15%;
		left: 50%;
		clip-path: polygon(50% 0%, 100% 38%, 82% 100%, 18% 100%, 0% 38%);
		animation:
			rotate-slow 35s linear infinite,
			pulse-glow 5s ease-in-out infinite;
		background: radial-gradient(circle, rgba(255, 0, 255, 0.1) 0%, transparent 70%);
		border-color: rgba(255, 0, 255, 0.3);
	}

	@media (max-width: 768px) {
		.floating-shapes {
			display: none;
		}
	}
</style>
