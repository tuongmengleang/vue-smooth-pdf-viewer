<script setup lang="ts">
import { ref } from 'vue'
import PdfViewer from './components/PdfViewer.vue'

// Demo PDF URL - replace with your own PDF
const pdfUrl = ref('https://mozilla.github.io/pdf.js/web/compressed.tracemonkey-pldi-09.pdf')

// For file upload demo
const fileBlob = ref<Blob | null>(null)
const useFileUpload = ref(false)

// Theme toggle
const theme = ref<'light' | 'dark'>('light')

// Event handlers
function handleLoaded(numPages: number) {
  console.log(`PDF loaded with ${numPages} pages`)
}

function handleError(error: Error) {
  console.error('PDF load error:', error)
}

function handlePageRendered(pageNum: number) {
  console.log(`Page ${pageNum} rendered`)
}

function handleScaleChange(scale: number) {
  console.log(`Scale changed to ${scale}`)
}

// File upload handler
function handleFileUpload(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (file && file.type === 'application/pdf') {
    fileBlob.value = file
    useFileUpload.value = true
  }
}

// Reset to URL
function resetToUrl() {
  useFileUpload.value = false
  fileBlob.value = null
}

// Toggle theme
function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}
</script>

<template>
  <div class="flex h-screen flex-col" :class="{ 'bg-gray-900': theme === 'dark', 'bg-gray-50': theme === 'light' }">
    <!-- Header -->
    <header
      class="flex items-center justify-between border-b px-4 py-3"
      :class="{
        'border-gray-200 bg-white': theme === 'light',
        'border-gray-700 bg-gray-800': theme === 'dark',
      }"
    >
      <h1
        class="text-lg font-semibold md:text-xl"
        :class="{
          'text-gray-800': theme === 'light',
          'text-white': theme === 'dark',
        }"
      >
        Vue Smooth PDF Viewer
      </h1>

      <div class="flex items-center gap-2 md:gap-4">
        <!-- File upload -->
        <label
          class="cursor-pointer rounded-lg px-3 py-1.5 text-sm font-medium transition-colors"
          :class="{
            'bg-blue-500 text-white hover:bg-blue-600': true,
          }"
        >
          Upload PDF
          <input
            type="file"
            accept="application/pdf"
            class="hidden"
            @change="handleFileUpload"
          />
        </label>

        <!-- Reset button (show when using file) -->
        <button
          v-if="useFileUpload"
          type="button"
          @click="resetToUrl"
          class="rounded-lg px-3 py-1.5 text-sm font-medium transition-colors"
          :class="{
            'bg-gray-200 text-gray-700 hover:bg-gray-300': theme === 'light',
            'bg-gray-700 text-gray-200 hover:bg-gray-600': theme === 'dark',
          }"
        >
          Use Demo URL
        </button>

        <!-- Theme toggle -->
        <button
          type="button"
          @click="toggleTheme"
          class="rounded-lg p-2 transition-colors"
          :class="{
            'hover:bg-gray-100': theme === 'light',
            'hover:bg-gray-700': theme === 'dark',
          }"
          :aria-label="theme === 'light' ? 'Switch to dark mode' : 'Switch to light mode'"
        >
          <!-- Sun icon (light mode) -->
          <svg
            v-if="theme === 'dark'"
            class="h-5 w-5 text-yellow-400"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"
            />
          </svg>
          <!-- Moon icon (dark mode) -->
          <svg
            v-else
            class="h-5 w-5 text-gray-600"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"
            />
          </svg>
        </button>
      </div>
    </header>

    <!-- PDF Viewer -->
    <main class="flex-1 overflow-hidden">
      <PdfViewer
        :src="useFileUpload && fileBlob ? fileBlob : pdfUrl"
        :initial-scale="1"
        :min-scale="0.5"
        :max-scale="4"
        :theme="theme"
        @loaded="handleLoaded"
        @error="handleError"
        @page-rendered="handlePageRendered"
        @scale-change="handleScaleChange"
      />
    </main>
  </div>
</template>