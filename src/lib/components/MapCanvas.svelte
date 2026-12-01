<script lang="ts">
	import { projectList } from '#lib/data/index.ts';
	import MapOverlay from '#lib/components/MapOverlay.svelte';
	import SelectionPanel from '#lib/components/SelectionPanel.svelte';
	import { MapController } from '#lib/engine/MapController.ts';
	import { MapScene } from '#lib/engine/MapScene.ts';
	import { buildWorld } from '#lib/engine/world/index.ts';
	import { connectMap, mapState, selectCity } from '#lib/state/map.svelte.ts';

	let canvas: HTMLCanvasElement;

	$effect(() => {
		let map: MapScene;

		try {
			map = new MapScene(canvas, { onReady: () => (mapState.ready = true) });
		} catch {
			mapState.failure = 'no-webgl';
			return;
		}

		canvas.addEventListener('webglcontextlost', (event) => {
			event.preventDefault();
			mapState.failure = 'lost';
		});

		const frame = { top: 84, bottom: 108, side: 24 };
		const world = buildWorld(map, projectList(), { fitTop: frame.top });

		const overview = () =>
			map.rig.fit(world.fitPoints, map.width, map.height, frame, { tx: 1, tz: 3.5, el: 0.56 });

		const controller = map.add(
			new MapController(
				map,
				world,
				{ overview, panelShift: true },
				{
					onHover: (text) => (mapState.hint = text),
					onSelect: (id) => selectCity(id)
				}
			)
		);

		connectMap(controller);

		map.onResize = () => {
			if (!map.rig.dragged && !controller.selected) {
				map.rig.flyTo(overview());
			}
		};

		map.rig.minR = 22;
		map.rig.flyTo(overview());
		map.rig.snap();

		if (import.meta.env.DEV || location.search.includes('debug')) {
			(window as unknown as { debugWorld: typeof world }).debugWorld = world;
		}

		map.start();

		return () => {
			connectMap(null);
			mapState.ready = false;
			map.dispose();
		};
	});
</script>

<canvas
	bind:this={canvas}
	class:ready={mapState.ready}
	aria-label="A white architectural model of all my projects, set in a lake.  Each type of project is an island, each
				city has a placard with its name, and an elevated transit line, one colour per skill, links every city
				back to the capital in the middle."
></canvas>

<MapOverlay />
<SelectionPanel />

<style>
	canvas {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		display: block;
		touch-action: pan-y;
		opacity: 0;
		transition: opacity var(--duration-fade) var(--ease-standard);
	}

	canvas.ready {
		opacity: 1;
	}
</style>
