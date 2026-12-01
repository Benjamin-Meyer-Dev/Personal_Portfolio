<script lang="ts">
	import { mapState } from '#lib/state/map.svelte.ts';

	const idleHint = 'Live 3D · Drag to Orbit · Click a city, a free lot or the transit line';
	const openHint = 'Drag to look around · Use the panel to play with this city';
	const hint = $derived(mapState.hint ?? (mapState.selected ? openHint : idleHint));
	const active = $derived(Boolean(mapState.hint));
</script>

<div class="overlay">
	{#if mapState.failure === 'no-webgl'}
		<p class="notice">The 3D map needs WebGL. Every project is listed below.</p>
	{:else if mapState.failure === 'lost'}
		<p class="notice" role="alert">
			The graphics card paused the 3D view. Reload the page to bring it back.
		</p>
	{:else if !mapState.ready}
		<p class="loading" role="status">
			<span class="dot" aria-hidden="true"></span>
			Building the model
		</p>
	{/if}
	<div class="bottom">
		<span class="hint" class:active aria-live="polite">
			<span class="dot" aria-hidden="true"></span>
			{hint}
		</span>
		<a class="cue" href="#systems">
			Scroll for every project, by type
			<span aria-hidden="true">↓</span>
		</a>
	</div>
</div>

<style>
	.overlay {
		position: absolute;
		inset: 0;
		z-index: var(--layer-overlay);
		pointer-events: none;
	}

	.dot {
		width: var(--dot-size);
		height: var(--dot-size);
		flex-shrink: 0;
		border-radius: var(--radius-round);
		background: currentColor;
		animation: pulse var(--duration-pulse) var(--ease-in-out) infinite;
	}

	@keyframes pulse {
		50% {
			opacity: 0.3;
		}
	}

	.loading,
	.notice {
		position: absolute;
		left: 50%;
		top: 50%;
		transform: translate(-50%, -50%);
		margin: 0;
	}

	.loading {
		padding: var(--space-12) var(--space-18);
		border-radius: var(--radius-pill);
		border: 1px solid var(--blue-line);
		background: var(--glass-95);
		display: inline-flex;
		align-items: center;
		gap: var(--space-10);
		font-family: var(--mono);
		font-size: var(--text-xs);
		letter-spacing: var(--tracking-wide-sm);
		color: var(--ink-3);
	}

	.loading .dot {
		width: 7px;
		height: 7px;
		background: var(--blue);
	}

	.notice {
		padding: var(--space-14) var(--space-18);
		border-radius: var(--radius-xl);
		border: 1px solid var(--notice-border);
		background: var(--notice-bg);
		font-size: var(--text-md);
		color: var(--notice-ink);
		pointer-events: auto;
	}

	.bottom {
		position: absolute;
		left: 0;
		right: 0;
		bottom: var(--space-22);
		padding: 0 var(--space-16);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: var(--space-10);
	}

	.hint {
		max-width: 100%;
		display: inline-flex;
		align-items: center;
		gap: var(--space-8);
		padding: var(--space-8) var(--space-14);
		border-radius: var(--radius-pill);
		background: var(--glass-90);
		border: 1px solid var(--line);
		backdrop-filter: blur(var(--blur-sm));
		font-family: var(--mono);
		font-size: var(--text-xs);
		color: var(--ink-4);
		text-align: center;
	}

	.hint.active {
		color: var(--ink);
	}

	.cue {
		pointer-events: auto;
		display: inline-flex;
		align-items: center;
		gap: var(--space-8);
		min-height: var(--control-height-sm);
		font-family: var(--mono);
		font-size: var(--text-2xs);
		letter-spacing: var(--tracking-wide-md);
		text-transform: uppercase;
		color: var(--ink-4);
		animation: nudge var(--duration-nudge) var(--ease-in-out) infinite;
	}

	.cue:hover {
		color: var(--ink);
	}

	@keyframes nudge {
		50% {
			transform: translateY(4px);
		}
	}
</style>
