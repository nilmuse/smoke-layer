# smoke-layer

Add animated smoke to an HTML container using Canvas 2D and your own texture image.

[![npm](https://img.shields.io/npm/v/smoke-layer.svg?colorB=brightgreen)](https://www.npmjs.com/package/smoke-layer)
[![NPM Downloads](https://img.shields.io/npm/dm/smoke-layer.svg?style=flat)](https://www.npmjs.com/package/smoke-layer)

[Demo](https://codepen.io/ux-ui/pen/oNOaLyx)

## Installation

```bash
npm install smoke-layer
```

## Quick start

In a browser app that uses a bundler, serve your own smoke texture with a transparent background at `/images/fog.png`.

Add a container with a nonzero width and height:

```html
<div id="smoke-layer" class="smoke-preview" aria-hidden="true"></div>
```

```css
.smoke-preview {
  height: 320px;
  overflow: hidden;
  background: #101820;
}
```

Run this TypeScript module once the container is in the DOM:

```ts
import { SmokeLayer } from 'smoke-layer';

const container = document.getElementById('smoke-layer');

if (!container) {
  throw new Error('Smoke container was not found');
}

const smokeLayer = new SmokeLayer({
  container,
  texture: '/images/fog.png',
  tintColor: '#98B4C9',
  opacity: 0.45,
});

smokeLayer.start();
```

The constructor adds a canvas to the container and loads the texture. Smoke appears after the texture loads. Call `smokeLayer.dispose()` before removing the container.

## API

The package exports `SmokeLayer` and the `SmokeLayerOptions` type:

```ts
import { SmokeLayer } from 'smoke-layer';
import type { SmokeLayerOptions } from 'smoke-layer';
```

### Options

Pass these options to `new SmokeLayer(options)`:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `HTMLElement` | Required | Element that receives the smoke canvas. |
| `texture` | `string` | Required | URL of the smoke texture image. |
| `tintColor` | `string` | `'#ffffff'` | Hex tint color, in `#rgb` or `#rrggbb` form. |
| `opacity` | `number` | `0.3` | Opacity multiplier applied to each particle, clamped to the range from `0` to `1`. |
| `smokeDensity` | `number` | `1` | Multiplier for particle density when the count is automatic. |
| `particleScale` | `number` | `1` | Scale factor for automatically sized particles. |
| `particleSize` | `number` | `undefined` | Base particle size in pixels. Actual size varies by particle, depth, and pulse. If omitted, the base size is calculated from the container dimensions. |
| `particleCount` | `number` | `undefined` | Requested particle count, rounded to the nearest integer and limited to the range from `1` to `maxParticleCount`. If omitted, the count is calculated from the smoke area and density. |
| `maxParticleCount` | `number` | `420` | Upper limit for particle count. |
| `maxDpr` | `number` | `2` | Maximum device pixel ratio used for the canvas drawing buffer. |
| `windX` | `number` | `6` | Base horizontal drift speed in pixels per second, adjusted by particle-specific drift and depth. |
| `windY` | `number` | `-8` | Base vertical drift speed in pixels per second, adjusted by particle-specific drift and depth. |
| `turbulence` | `number` | `1` | Multiplier for sway, pulse, and depth movement. |
| `animationSpeed` | `number` | `1` | Time scale for animation updates. |

### Methods

- `start()` starts or resumes the animation loop.
- `stop()` pauses the animation loop and keeps the canvas and observers.
- `dispose()` stops animation, disconnects observers, and removes the canvas. Create a new instance if you need the effect again after disposal.

## Adjust smoke motion

To adjust the smoke motion, create this instance instead of the one in Quick start, using the same `container` and texture:

```ts
const smokeLayer = new SmokeLayer({
  container,
  texture: '/images/fog.png',
  tintColor: '#98B4C9',
  opacity: 0.45,
  particleSize: 280,
  windX: 5,
  windY: -9,
  turbulence: 1.5,
  animationSpeed: 1.25,
});

smokeLayer.start();
```

## Vue 3

This component uses the same texture URL as the Quick start example and disposes of the layer when it unmounts:

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, shallowRef } from 'vue';
import { SmokeLayer } from 'smoke-layer';

const containerRef = ref<HTMLDivElement | null>(null);
const layerRef = shallowRef<SmokeLayer | null>(null);

onMounted(() => {
  if (!containerRef.value) return;

  layerRef.value = new SmokeLayer({
    container: containerRef.value,
    texture: '/images/fog.png',
  });
  layerRef.value.start();
});

onBeforeUnmount(() => {
  layerRef.value?.dispose();
  layerRef.value = null;
});
</script>

<template>
  <div ref="containerRef" class="smoke-preview" aria-hidden="true"></div>
</template>

<style scoped>
.smoke-preview {
  height: 320px;
  overflow: hidden;
  background: #101820;
}
</style>
```

## Browser support

Create the layer in the browser once its container is in the DOM. It needs Canvas 2D and `requestAnimationFrame`. The container must have a nonzero width and height, and the texture URL must be accessible to the browser. Cross-origin textures need a server that allows CORS requests.

The layer adapts to changes in the container size and device pixel ratio. It uses `ResizeObserver` when available and falls back to window resize events otherwise. Rendering pauses when the document is hidden. If `IntersectionObserver` is available, it also pauses when the container leaves the viewport.

## License

[MIT](./LICENSE)
