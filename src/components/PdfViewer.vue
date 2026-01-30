<script setup lang="ts">
import { ref, shallowRef, computed, onMounted, onUnmounted, watch, nextTick } from 'vue'
import * as pdfjsLib from 'pdfjs-dist'
import type { PDFDocumentProxy, PDFPageProxy, RenderTask, OnProgressParameters } from 'pdfjs-dist'

// Configure pdf.js worker
pdfjsLib.GlobalWorkerOptions.workerSrc = new URL(
  'pdfjs-dist/build/pdf.worker.min.mjs',
  import.meta.url
).toString()

// Props definition
interface Props {
  src: string | Blob | ArrayBuffer
  initialScale?: number
  minScale?: number
  maxScale?: number
  theme?: 'light' | 'dark'
}

const props = withDefaults(defineProps<Props>(), {
  initialScale: 1,
  minScale: 0.5,
  maxScale: 4,
  theme: 'light',
})

// Emits
const emit = defineEmits<{
  (e: 'loaded', numPages: number): void
  (e: 'error', error: Error): void
  (e: 'pageRendered', pageNum: number): void
  (e: 'scaleChange', scale: number): void
}>()

// State
const containerRef = ref<HTMLDivElement | null>(null)
const scrollContainerRef = ref<HTMLDivElement | null>(null)
const pagesContainerRef = ref<HTMLDivElement | null>(null)
// Use shallowRef for pdf.js objects to avoid Vue's Proxy wrapper
// which breaks access to private class fields (e.g., #pagePromises)
const pdfDoc = shallowRef<PDFDocumentProxy | null>(null)
const pages = shallowRef<PDFPageProxy[]>([])
const pageCanvases = shallowRef<Map<number, HTMLCanvasElement>>(new Map())
const renderedPages = shallowRef<Set<number>>(new Set())
const renderTasks = shallowRef<Map<number, RenderTask>>(new Map())

const scale = ref(props.initialScale)
const isLoading = ref(true)
const loadingProgress = ref(0)
const error = ref<Error | null>(null)
const numPages = ref(0)
const currentPage = ref(1)

// Touch/Gesture state
const isPinching = ref(false)
const initialPinchDistance = ref(0)
const initialPinchScale = ref(1)
const pinchCenter = ref<{ x: number; y: number } | null>(null)
const lastTapTime = ref(0)
const lastTapPosition = ref<{ x: number; y: number } | null>(null)
const gestureEndTimeout = ref<number | null>(null)

// Visual transform state (for smooth CSS-based zoom during gestures)
const visualScale = ref(1) // Multiplier on top of base scale during gesture
const transformOrigin = ref('center center')
const isGestureActive = ref(false)

// Page dimensions (based on first page)
const baseDimensions = ref<{ width: number; height: number } | null>(null)

// Computed
const containerClass = computed(() => ({
  'pdf-viewer-container': true,
  'bg-gray-100': props.theme === 'light',
  'bg-gray-900': props.theme === 'dark',
}))

const pageClass = computed(() => ({
  'shadow-lg rounded-sm': true,
  'bg-white': props.theme === 'light',
  'bg-gray-800': props.theme === 'dark',
}))

// Load PDF document
async function loadPdf() {
  isLoading.value = true
  error.value = null
  loadingProgress.value = 0

  // Cleanup previous document
  await cleanup()

  try {
    let source: string | ArrayBuffer | { data: ArrayBuffer }

    if (props.src instanceof Blob) {
      source = { data: await props.src.arrayBuffer() }
    } else if (props.src instanceof ArrayBuffer) {
      source = { data: props.src }
    } else {
      source = props.src
    }

    const loadingTask = pdfjsLib.getDocument(source)

    loadingTask.onProgress = (progress: OnProgressParameters) => {
      if (progress.total > 0) {
        loadingProgress.value = Math.round((progress.loaded / progress.total) * 100)
      }
    }

    pdfDoc.value = await loadingTask.promise
    numPages.value = pdfDoc.value.numPages

    // Load all page proxies
    const pagePromises: Promise<PDFPageProxy>[] = []
    for (let i = 1; i <= numPages.value; i++) {
      pagePromises.push(pdfDoc.value.getPage(i))
    }
    pages.value = await Promise.all(pagePromises)

    // Get base dimensions from first page
    const firstPage = pages.value[0]
    if (firstPage) {
      const viewport = firstPage.getViewport({ scale: 1 })
      baseDimensions.value = {
        width: viewport.width,
        height: viewport.height,
      }
    }

    emit('loaded', numPages.value)
  } catch (err) {
    error.value = err instanceof Error ? err : new Error(String(err))
    emit('error', error.value)
  } finally {
    isLoading.value = false
  }

  // Wait for DOM to render the pages container (v-else block)
  // MUST happen after isLoading = false, otherwise the container doesn't exist
  if (!error.value) {
    await nextTick()
    attachScrollListener()
    renderVisiblePages()
  }
}

// Render a single page
async function renderPage(pageNum: number, forceRerender = false): Promise<void> {
  if (!pdfDoc.value || pageNum < 1 || pageNum > numPages.value) return
  if (renderedPages.value.has(pageNum) && !forceRerender) return

  // Cancel existing render task for this page
  const existingTask = renderTasks.value.get(pageNum)
  if (existingTask) {
    existingTask.cancel()
    renderTasks.value.delete(pageNum)
  }

  const page = pages.value[pageNum - 1]
  if (!page) return

  const canvas = pageCanvases.value.get(pageNum)
  if (!canvas) return

  const ctx = canvas.getContext('2d')
  if (!ctx) return

  // Calculate viewport with device pixel ratio for sharp rendering
  const devicePixelRatio = window.devicePixelRatio || 1
  const viewport = page.getViewport({ scale: scale.value * devicePixelRatio })

  // Set canvas size accounting for device pixel ratio
  canvas.width = viewport.width
  canvas.height = viewport.height

  // Scale canvas display size
  canvas.style.width = `${viewport.width / devicePixelRatio}px`
  canvas.style.height = `${viewport.height / devicePixelRatio}px`

  try {
    const renderTask = page.render({
      canvasContext: ctx,
      viewport,
      canvas,
    })
    renderTasks.value.set(pageNum, renderTask)

    await renderTask.promise
    renderedPages.value.add(pageNum)
    renderTasks.value.delete(pageNum)
    emit('pageRendered', pageNum)
  } catch (err) {
    // Ignore cancelled render tasks
    if (err instanceof Error && err.name !== 'RenderingCancelledException') {
      console.error(`Error rendering page ${pageNum}:`, err)
    }
  }
}

// Render visible pages using Intersection Observer
function renderVisiblePages() {
  if (!scrollContainerRef.value || !pagesContainerRef.value) return

  const containerRect = scrollContainerRef.value.getBoundingClientRect()
  const pageElements = pagesContainerRef.value.querySelectorAll('[data-page-num]')

  pageElements.forEach((element) => {
    const pageNum = parseInt(element.getAttribute('data-page-num') || '0', 10)
    const rect = element.getBoundingClientRect()

    // Check if page is visible (with some buffer for preloading)
    const buffer = 200
    const isVisible =
      rect.bottom >= containerRect.top - buffer &&
      rect.top <= containerRect.bottom + buffer

    if (isVisible && !renderedPages.value.has(pageNum)) {
      renderPage(pageNum)
    }
  })
}

// Re-render all visible pages (after scale change)
async function rerenderAllPages() {
  renderedPages.value.clear()

  // Cancel all existing render tasks
  renderTasks.value.forEach((task) => task.cancel())
  renderTasks.value.clear()

  await nextTick()
  renderVisiblePages()
}

// Zoom controls
function zoomIn() {
  setScale(Math.min(scale.value + 0.25, props.maxScale))
}

function zoomOut() {
  setScale(Math.max(scale.value - 0.25, props.minScale))
}

function resetZoom() {
  setScale(1)
}

function setScale(newScale: number) {
  const clampedScale = Math.max(props.minScale, Math.min(newScale, props.maxScale))
  if (clampedScale !== scale.value) {
    scale.value = clampedScale
    emit('scaleChange', clampedScale)
    rerenderAllPages()
  }
}

// Touch gesture handlers
function getTouchDistance(touches: TouchList): number {
  if (touches.length < 2) return 0
  const touch0 = touches[0]
  const touch1 = touches[1]
  if (!touch0 || !touch1) return 0
  const dx = touch0.clientX - touch1.clientX
  const dy = touch0.clientY - touch1.clientY
  return Math.sqrt(dx * dx + dy * dy)
}

function getTouchCenter(touches: TouchList): { x: number; y: number } | null {
  if (touches.length < 2) return null
  const touch0 = touches[0]
  const touch1 = touches[1]
  if (!touch0 || !touch1) return null
  return {
    x: (touch0.clientX + touch1.clientX) / 2,
    y: (touch0.clientY + touch1.clientY) / 2,
  }
}

function getPointInContainer(clientX: number, clientY: number): { x: number; y: number } | null {
  if (!scrollContainerRef.value) return null
  const rect = scrollContainerRef.value.getBoundingClientRect()
  return {
    x: clientX - rect.left + scrollContainerRef.value.scrollLeft,
    y: clientY - rect.top + scrollContainerRef.value.scrollTop,
  }
}

function handleTouchStart(event: TouchEvent) {
  // Clear any pending gesture end
  if (gestureEndTimeout.value) {
    clearTimeout(gestureEndTimeout.value)
    gestureEndTimeout.value = null
  }

  if (event.touches.length === 2) {
    // Start pinch gesture
    isPinching.value = true
    isGestureActive.value = true
    initialPinchDistance.value = getTouchDistance(event.touches)
    initialPinchScale.value = scale.value
    visualScale.value = 1

    // Calculate pinch center relative to scroll container
    const center = getTouchCenter(event.touches)
    if (center && scrollContainerRef.value) {
      pinchCenter.value = getPointInContainer(center.x, center.y)

      // Set transform origin to pinch center
      if (pinchCenter.value && pagesContainerRef.value) {
        transformOrigin.value = `${pinchCenter.value.x}px ${pinchCenter.value.y}px`
      }
    }

    event.preventDefault()
  } else if (event.touches.length === 1) {
    const touch = event.touches[0]
    if (!touch) return

    // Double-tap detection
    const now = Date.now()
    const timeSinceLastTap = now - lastTapTime.value
    const currentPos = { x: touch.clientX, y: touch.clientY }

    // Check if tap is near the last tap position (within 50px)
    const isNearLastTap = lastTapPosition.value
      ? Math.abs(currentPos.x - lastTapPosition.value.x) < 50 &&
        Math.abs(currentPos.y - lastTapPosition.value.y) < 50
      : false

    if (timeSinceLastTap < 300 && timeSinceLastTap > 0 && isNearLastTap) {
      // Double tap detected
      event.preventDefault()
      handleDoubleTap(touch.clientX, touch.clientY)
      lastTapTime.value = 0
      lastTapPosition.value = null
    } else {
      lastTapTime.value = now
      lastTapPosition.value = currentPos
    }
  }
}

function handleTouchMove(event: TouchEvent) {
  if (!isPinching.value || event.touches.length !== 2) return

  event.preventDefault()

  const currentDistance = getTouchDistance(event.touches)
  if (initialPinchDistance.value === 0) return

  // Calculate visual scale ratio
  const scaleRatio = currentDistance / initialPinchDistance.value
  const targetScale = initialPinchScale.value * scaleRatio

  // Clamp to min/max bounds
  const clampedScale = Math.max(props.minScale, Math.min(targetScale, props.maxScale))

  // Visual scale is the ratio between target and current base scale
  visualScale.value = clampedScale / scale.value

  // Update pinch center as fingers move
  const center = getTouchCenter(event.touches)
  if (center) {
    const containerPoint = getPointInContainer(center.x, center.y)
    if (containerPoint) {
      pinchCenter.value = containerPoint
      transformOrigin.value = `${containerPoint.x}px ${containerPoint.y}px`
    }
  }
}

function handleTouchEnd(event: TouchEvent) {
  if (event.touches.length < 2 && isPinching.value) {
    isPinching.value = false

    // Debounce the actual scale application to allow for gesture continuation
    gestureEndTimeout.value = window.setTimeout(() => {
      commitGestureZoom()
    }, 100)
  }
}

function commitGestureZoom() {
  if (!isGestureActive.value) return

  const newScale = scale.value * visualScale.value
  const clampedScale = Math.max(props.minScale, Math.min(newScale, props.maxScale))

  // Store scroll position info before changing scale
  const scrollContainer = scrollContainerRef.value
  const focalPoint = pinchCenter.value

  if (scrollContainer && focalPoint && clampedScale !== scale.value) {
    // Calculate the scroll position that keeps the focal point stationary
    const scaleRatio = clampedScale / scale.value

    // Current scroll position
    const scrollLeft = scrollContainer.scrollLeft
    const scrollTop = scrollContainer.scrollTop

    // Calculate new scroll position to maintain focal point
    const newScrollLeft = focalPoint.x * scaleRatio - (focalPoint.x - scrollLeft)
    const newScrollTop = focalPoint.y * scaleRatio - (focalPoint.y - scrollTop)

    // Reset visual transform
    visualScale.value = 1
    isGestureActive.value = false

    // Apply the actual scale
    scale.value = clampedScale
    emit('scaleChange', clampedScale)

    // Re-render and restore scroll position
    nextTick(() => {
      scrollContainer.scrollLeft = Math.max(0, newScrollLeft)
      scrollContainer.scrollTop = Math.max(0, newScrollTop)
      rerenderAllPages()
    })
  } else {
    // Reset visual transform without scale change
    visualScale.value = 1
    isGestureActive.value = false
  }

  // Reset gesture state
  pinchCenter.value = null
  initialPinchDistance.value = 0
  initialPinchScale.value = scale.value
}

function handleDoubleTap(clientX: number, clientY: number) {
  if (!scrollContainerRef.value) return

  const scrollContainer = scrollContainerRef.value
  const focalPoint = getPointInContainer(clientX, clientY)
  if (!focalPoint) return

  // Toggle between 1x and 2x zoom
  const targetScale = scale.value < 1.5 ? 2 : 1
  const scaleRatio = targetScale / scale.value

  // Calculate new scroll position to zoom towards tap point
  const scrollLeft = scrollContainer.scrollLeft
  const scrollTop = scrollContainer.scrollTop

  const newScrollLeft = focalPoint.x * scaleRatio - (focalPoint.x - scrollLeft)
  const newScrollTop = focalPoint.y * scaleRatio - (focalPoint.y - scrollTop)

  // Apply scale with smooth transition
  scale.value = targetScale
  emit('scaleChange', targetScale)

  nextTick(() => {
    // Smoothly scroll to the new position
    scrollContainer.scrollTo({
      left: Math.max(0, newScrollLeft),
      top: Math.max(0, newScrollTop),
      behavior: 'smooth',
    })
    rerenderAllPages()
  })
}

// Scroll handler for updating current page and lazy loading
function handleScroll() {
  if (!scrollContainerRef.value || !pagesContainerRef.value) return

  renderVisiblePages()

  // Update current page based on scroll position
  const containerRect = scrollContainerRef.value.getBoundingClientRect()
  const pageElements = pagesContainerRef.value.querySelectorAll('[data-page-num]')

  let closestPage = 1
  let closestDistance = Infinity

  pageElements.forEach((element) => {
    const pageNum = parseInt(element.getAttribute('data-page-num') || '1', 10)
    const rect = element.getBoundingClientRect()
    const distance = Math.abs(rect.top - containerRect.top)

    if (distance < closestDistance) {
      closestDistance = distance
      closestPage = pageNum
    }
  })

  currentPage.value = closestPage
}

// Register canvas ref
function setCanvasRef(el: HTMLCanvasElement | null, pageNum: number) {
  if (el) {
    pageCanvases.value.set(pageNum, el)
  } else {
    pageCanvases.value.delete(pageNum)
  }
}

// Cleanup resources
async function cleanup() {
  // Cancel all render tasks
  renderTasks.value.forEach((task) => task.cancel())
  renderTasks.value.clear()

  // Destroy PDF document
  if (pdfDoc.value) {
    await pdfDoc.value.destroy()
    pdfDoc.value = null
  }

  // Clear state
  pages.value = []
  pageCanvases.value.clear()
  renderedPages.value.clear()
  baseDimensions.value = null
}

// Page placeholder dimensions
function getPageStyle(pageNum: number) {
  if (!baseDimensions.value) {
    return {
      width: '100%',
      aspectRatio: '8.5 / 11', // Default US Letter ratio
    }
  }

  // Use actual page dimensions if available
  const page = pages.value[pageNum - 1]
  if (page) {
    const viewport = page.getViewport({ scale: 1 })
    return {
      width: `${viewport.width * scale.value}px`,
      height: `${viewport.height * scale.value}px`,
    }
  }

  return {
    width: `${baseDimensions.value.width * scale.value}px`,
    height: `${baseDimensions.value.height * scale.value}px`,
  }
}

// Watch for src changes
watch(
  () => props.src,
  () => {
    loadPdf()
  }
)

// Watch for initial scale changes
watch(
  () => props.initialScale,
  (newScale) => {
    setScale(newScale)
  }
)

// Attach scroll listener (called after loading completes and DOM is ready)
function attachScrollListener() {
  if (scrollContainerRef.value) {
    scrollContainerRef.value.addEventListener('scroll', handleScroll, { passive: true })
  }
}

// Lifecycle
onMounted(() => {
  loadPdf()

  // Add resize observer to re-render on container resize
  if (containerRef.value) {
    const resizeObserver = new ResizeObserver(() => {
      rerenderAllPages()
    })
    resizeObserver.observe(containerRef.value)
  }
})

onUnmounted(() => {
  cleanup()

  if (gestureEndTimeout.value) {
    clearTimeout(gestureEndTimeout.value)
  }
})
</script>

<template>
  <div
    ref="containerRef"
    :class="containerClass"
    class="relative flex h-full w-full flex-col overflow-hidden"
  >
    <!-- Controls Bar -->
    <div
      class="flex items-center justify-between border-b px-3 py-2 md:px-4"
      :class="{
        'border-gray-200 bg-white': theme === 'light',
        'border-gray-700 bg-gray-800': theme === 'dark',
      }"
    >
      <!-- Page indicator -->
      <div
        class="text-sm font-medium"
        :class="{
          'text-gray-700': theme === 'light',
          'text-gray-200': theme === 'dark',
        }"
      >
        <span v-if="numPages > 0">
          Page {{ currentPage }} of {{ numPages }}
        </span>
      </div>

      <!-- Zoom controls -->
      <div class="flex items-center gap-1 md:gap-2">
        <button
          type="button"
          :disabled="scale <= minScale"
          @click="zoomOut"
          class="rounded-lg p-2 transition-colors disabled:opacity-50"
          :class="{
            'hover:bg-gray-100 active:bg-gray-200': theme === 'light',
            'hover:bg-gray-700 active:bg-gray-600': theme === 'dark',
          }"
          aria-label="Zoom out"
        >
          <svg
            class="h-5 w-5"
            :class="{
              'text-gray-700': theme === 'light',
              'text-gray-200': theme === 'dark',
            }"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M20 12H4"
            />
          </svg>
        </button>

        <button
          type="button"
          @click="resetZoom"
          class="min-w-[60px] rounded-lg px-2 py-1 text-sm font-medium transition-colors"
          :class="{
            'text-gray-700 hover:bg-gray-100 active:bg-gray-200': theme === 'light',
            'text-gray-200 hover:bg-gray-700 active:bg-gray-600': theme === 'dark',
          }"
          aria-label="Reset zoom"
        >
          {{ Math.round(scale * 100) }}%
        </button>

        <button
          type="button"
          :disabled="scale >= maxScale"
          @click="zoomIn"
          class="rounded-lg p-2 transition-colors disabled:opacity-50"
          :class="{
            'hover:bg-gray-100 active:bg-gray-200': theme === 'light',
            'hover:bg-gray-700 active:bg-gray-600': theme === 'dark',
          }"
          aria-label="Zoom in"
        >
          <svg
            class="h-5 w-5"
            :class="{
              'text-gray-700': theme === 'light',
              'text-gray-200': theme === 'dark',
            }"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M12 4v16m8-8H4"
            />
          </svg>
        </button>
      </div>
    </div>

    <!-- Loading State -->
    <div
      v-if="isLoading"
      class="absolute inset-0 z-10 flex flex-col items-center justify-center"
      :class="{
        'bg-gray-100': theme === 'light',
        'bg-gray-900': theme === 'dark',
      }"
    >
      <div class="mb-4 h-8 w-8 animate-spin rounded-full border-4 border-blue-500 border-t-transparent"></div>
      <p
        class="text-sm"
        :class="{
          'text-gray-600': theme === 'light',
          'text-gray-400': theme === 'dark',
        }"
      >
        Loading PDF... {{ loadingProgress }}%
      </p>
    </div>

    <!-- Error State -->
    <div
      v-else-if="error"
      class="flex flex-1 flex-col items-center justify-center p-4"
    >
      <svg
        class="mb-4 h-12 w-12 text-red-500"
        fill="none"
        stroke="currentColor"
        viewBox="0 0 24 24"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          stroke-width="2"
          d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"
        />
      </svg>
      <p
        class="mb-2 text-lg font-semibold"
        :class="{
          'text-gray-800': theme === 'light',
          'text-gray-100': theme === 'dark',
        }"
      >
        Failed to load PDF
      </p>
      <p
        class="mb-4 max-w-md text-center text-sm"
        :class="{
          'text-gray-600': theme === 'light',
          'text-gray-400': theme === 'dark',
        }"
      >
        {{ error.message }}
      </p>
      <button
        type="button"
        @click="loadPdf"
        class="rounded-lg bg-blue-500 px-4 py-2 text-white transition-colors hover:bg-blue-600 active:bg-blue-700"
      >
        Retry
      </button>
    </div>

    <!-- PDF Pages Container -->
    <div
      v-else
      ref="scrollContainerRef"
      class="pdf-scroll-container flex-1 overflow-auto overscroll-contain"
      :class="{
        'bg-gray-200': theme === 'light',
        'bg-gray-900': theme === 'dark',
      }"
      @touchstart="handleTouchStart"
      @touchmove="handleTouchMove"
      @touchend="handleTouchEnd"
    >
      <div
        ref="pagesContainerRef"
        class="inline-flex min-w-full flex-col gap-4 p-4 md:gap-6 md:p-6"
        :style="{
          transform: isGestureActive ? `scale(${visualScale})` : 'none',
          transformOrigin: transformOrigin,
          willChange: isGestureActive ? 'transform' : 'auto',
        }"
      >
        <div
          v-for="pageNum in numPages"
          :key="pageNum"
          :data-page-num="pageNum"
          :class="pageClass"
          class="mx-auto flex shrink-0 items-center justify-center overflow-hidden"
          :style="getPageStyle(pageNum)"
        >
          <canvas
            :ref="(el) => setCanvasRef(el as HTMLCanvasElement | null, pageNum)"
            class="block"
          />
        </div>
      </div>
    </div>
  </div>
</template>