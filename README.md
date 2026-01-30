# Vue Smooth PDF Viewer

A mobile-first, reusable PDF viewer component built with Vue 3, TypeScript, TailwindCSS, and pdf.js.

## Features

- Load PDFs from URL, Blob, or ArrayBuffer
- Smooth pinch-to-zoom and double-tap zoom
- Touch-optimized zoom controls
- Vertical scroll with natural momentum
- Lazy rendering of pages (only visible pages render)
- No layout shift while pages render
- Light/dark theme support
- Responsive layout (mobile, tablet, desktop)
- Accessible controls with ARIA labels
- Proper cleanup of pdf.js resources

## Installation

```bash
pnpm install
```

### Dependencies

The project uses:
- `pdfjs-dist` - Mozilla's PDF.js library
- `tailwindcss` - Utility-first CSS framework
- `@tailwindcss/vite` - Vite plugin for Tailwind CSS 4

## Development

```bash
pnpm dev
```

## Build

```bash
pnpm build
```

## pdf.js Worker Configuration

The pdf.js worker is automatically configured using Vite's URL import feature:

```typescript
import * as pdfjsLib from 'pdfjs-dist'

pdfjsLib.GlobalWorkerOptions.workerSrc = new URL(
  'pdfjs-dist/build/pdf.worker.min.mjs',
  import.meta.url
).toString()
```

This approach:
- Works with Vite's build system
- Properly bundles the worker file
- Handles cache busting automatically
- Works in both development and production

## Usage

```vue
<script setup lang="ts">
import PdfViewer from './components/PdfViewer.vue'

const pdfUrl = 'https://example.com/document.pdf'
</script>

<template>
  <PdfViewer
    :src="pdfUrl"
    :initial-scale="1"
    :min-scale="0.5"
    :max-scale="4"
    theme="light"
    @loaded="(pages) => console.log(`Loaded ${pages} pages`)"
    @error="(err) => console.error(err)"
    @page-rendered="(page) => console.log(`Page ${page} rendered`)"
    @scale-change="(scale) => console.log(`Scale: ${scale}`)"
  />
</template>
```

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `src` | `string \| Blob \| ArrayBuffer` | required | PDF source (URL, Blob, or ArrayBuffer) |
| `initialScale` | `number` | `1` | Initial zoom level |
| `minScale` | `number` | `0.5` | Minimum zoom level |
| `maxScale` | `number` | `4` | Maximum zoom level |
| `theme` | `'light' \| 'dark'` | `'light'` | Color theme |

### Events

| Event | Payload | Description |
|-------|---------|-------------|
| `loaded` | `number` | Emitted when PDF loads, with total page count |
| `error` | `Error` | Emitted on load failure |
| `pageRendered` | `number` | Emitted when a page finishes rendering |
| `scaleChange` | `number` | Emitted when zoom level changes |

## Rendering Flow

1. **PDF Loading**: When `src` prop changes or component mounts, `loadPdf()` is called
2. **Document Parsing**: pdf.js parses the PDF and returns page proxies
3. **Dimension Calculation**: First page dimensions are used to set placeholder sizes (prevents layout shift)
4. **Lazy Rendering**: Only visible pages (plus 200px buffer) are rendered via `renderVisiblePages()`
5. **High-DPI Support**: Canvas renders at `devicePixelRatio` scale for sharp text on Retina displays
6. **Re-render on Zoom**: When scale changes, all rendered pages are cleared and visible pages re-render

## Zoom Logic

### Touch Gestures
- **Pinch-to-zoom**: Tracks two-finger distance changes and adjusts scale proportionally
- **Double-tap**: Toggles between 1x and 2x zoom
- **Sensitivity**: Pinch delta is multiplied by 0.005 for smooth zooming

### Button Controls
- **Zoom In/Out**: Adjusts scale by 0.25 increments
- **Reset**: Click the percentage display to reset to 1x zoom
- **Clamping**: Scale is always clamped between `minScale` and `maxScale`

## Mobile Performance Optimizations

1. **Passive Event Listeners**: Scroll events use `{ passive: true }` for smoother scrolling
2. **Canvas Pooling**: Each page has its own canvas, only visible ones are rendered
3. **Render Task Cancellation**: When zooming, in-flight render tasks are cancelled to prevent stacking
4. **Device Pixel Ratio**: Renders at native resolution then CSS-scales down for optimal quality/performance
5. **Touch Event Prevention**: Pinch gestures prevent default to avoid browser zoom conflicts
6. **Overscroll Containment**: `overscroll-contain` class prevents pull-to-refresh interference
7. **User Select Prevention**: Disables text selection during pinch gestures
8. **RequestAnimationFrame-free**: Uses pdf.js's internal rendering which handles frame timing

## Resource Cleanup

The component properly cleans up on unmount:
- Cancels all pending render tasks
- Destroys the PDF document (releases memory)
- Clears canvas references
- Clears timeout handles

## Browser Support

- Chrome/Edge 88+
- Safari 14+
- Firefox 85+
- iOS Safari 14+
- Chrome for Android 88+

## License

MIT