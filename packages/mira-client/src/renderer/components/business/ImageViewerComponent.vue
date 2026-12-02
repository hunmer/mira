<template>
  <div ref="viewerContainerRef" class="relative flex flex-grow flex-col items-center justify-center w-full">
    <!-- 图片容器 - 使用 VViewer 组件的内嵌模式 -->
    <div class="relative flex flex-grow items-center justify-center w-full h-full min-h-[400px]">
      <div
        v-for="entry in viewerImages"
        :key="entry.url"
        class="absolute inset-0"
        :class="{ invisible: entry === pendingImage }"
      >
        <VViewer
          :options="viewerOptions"
          @inited="onViewerInited(entry, $event)"
          @viewed="showImage(entry)"
        >
          <img
            :src="entry.url"
            :alt="entry.name"
            class="hidden"
            @error="handleImageError(entry)"
          >
        </VViewer>
      </div>
      
      <!-- 无图片时的占位符 -->
      <div
        v-if="!image"
        class="flex items-center justify-center w-96 h-96 bg-accent rounded-lg"
      >
        <StatusImage name="empty" size="large" />
      </div>
    </div>

    <!-- 图片加载状态 -->
    <div 
      v-if="loading && !displayedImage"
      class="absolute inset-0 flex items-center justify-center bg-background/80"
    >
      <div class="flex flex-col items-center space-y-2">
        <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-primary"></div>
        <span class="text-sm text-muted-foreground">{{ $t('business.imageView.loading') }}</span>
      </div>
    </div>

    <!-- 错误状态 -->
    <div 
      v-if="error"
      class="absolute inset-0 flex items-center justify-center bg-background/80"
    >
      <div class="flex flex-col items-center space-y-2">
        <StatusImage name="load_failed" size="large" />
        <span class="text-sm text-muted-foreground">{{ $t('business.imageView.loadFailed') }}</span>
      </div>
    </div>

    <!-- 底部工具栏 -->
    <div class="absolute bottom-6 flex items-center space-x-2 rounded-full border border-border bg-background/80 p-2 backdrop-blur-md">
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="zoomIn"
      >
        <span class="material-icons text-muted-foreground">zoom_in</span>
      </button>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="zoomOut"
      >
        <span class="material-icons text-muted-foreground">zoom_out</span>
      </button>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="resetZoom"
      >
        <span class="material-icons text-muted-foreground">zoom_out_map</span>
      </button>
      <div class="h-6 border-l border-border"></div>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="rotateLeft"
      >
        <span class="material-icons text-muted-foreground">rotate_90_degrees_ccw</span>
      </button>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="rotateRight"
      >
        <span class="material-icons text-muted-foreground">rotate_90_degrees_cw</span>
      </button>
      <div class="h-6 border-l border-border"></div>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="flipHorizontal"
      >
        <span class="material-icons text-muted-foreground">flip</span>
      </button>
      <button
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="flipVertical"
      >
        <span class="material-icons text-muted-foreground" style="transform: rotate(90deg);">flip</span>
      </button>
      <div v-if="canCrop" class="h-6 border-l border-border"></div>
      <button
        v-if="canCrop"
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        :title="$t('preview.imagePreview.crop')"
        @click="emit('crop')"
      >
        <span class="material-icons text-muted-foreground">content_cut</span>
      </button>
      <div class="h-6 border-l border-border"></div>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="reset"
      >
        <span class="material-icons text-muted-foreground">restart_alt</span>
      </button>
      <button 
        class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted"
        @click="toggleFullscreen"
      >
        <span class="material-icons text-muted-foreground">fullscreen</span>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, shallowRef, watch, computed, onMounted, onUnmounted } from 'vue'
import { component as VViewer } from 'v-viewer'
import type Viewer from 'viewerjs'
import StatusImage from '@renderer/components/common/StatusImage.vue'
import type { FileInfo } from '../../../shared/types'
import { getCacheBustedPreviewImageSource, isCroppableImage } from '../../utils/fileUtils'

interface Props {
  image?: FileInfo
  cacheKey?: string | number
}

interface Emits {
  (e: 'zoom-in'): void
  (e: 'zoom-out'): void
  (e: 'zoom-reset'): void
  (e: 'rotate-left'): void
  (e: 'rotate-right'): void
  (e: 'toggle-fullscreen'): void
  (e: 'crop'): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

// 仅可按原格式回写的图片（jpg/png/webp）且不在回收站时提供裁切
const canCrop = computed(() => isCroppableImage(props.image?.name) && !props.image?.recycled)

// 本地路径转 file:// URL
const imageUrl = computed(() => getCacheBustedPreviewImageSource(props.image, props.cacheKey))
type InlineViewer = Viewer & {
  fulled?: boolean
  resize?: () => void
}

interface ViewerImage {
  url: string
  name: string
  viewer?: InlineViewer
}

const displayedImage = shallowRef<ViewerImage>()
const pendingImage = shallowRef<ViewerImage>()
const viewerImages = computed(() => [displayedImage.value, pendingImage.value]
  .filter((entry): entry is ViewerImage => entry !== undefined))

const loading = ref(false)
const error = ref(false)
const viewerInstance = shallowRef<InlineViewer>()
const viewerContainerRef = ref<HTMLElement | null>(null)
const flipHorizontalState = ref(1) // 1 或 -1
const flipVerticalState = ref(1)   // 1 或 -1
let resizeObserver: ResizeObserver | null = null
let resizeFrame = 0

// v-viewer 配置选项
const viewerOptions = ref({
  inline: true,
  button: false,
  navbar: false,
  title: false,
  toolbar: false,
  tooltip: false,
  movable: true,
  zoomable: true,
  rotatable: true,
  scalable: true,
  transition: false,
  fullscreen: true,  // 允许全屏
  keyboard: false,
  backdrop: true,    // 启用背景遮罩
  focus: true,       // 聚焦到viewer
  zIndex: 9999       // 设置高z-index
})

function clearPendingImage() {
  if (pendingImage.value) URL.revokeObjectURL(pendingImage.value.url)
  pendingImage.value = undefined
}

function clearDisplayedImage() {
  if (displayedImage.value) URL.revokeObjectURL(displayedImage.value.url)
  displayedImage.value = undefined
  viewerInstance.value = undefined
}

function handleImageError(entry?: ViewerImage) {
  if (entry && entry !== pendingImage.value) return
  clearPendingImage()
  clearDisplayedImage()
  loading.value = false
  error.value = true
}

// 等 ViewerJS 完成渲染，再在同一次更新中替换旧图。
function showImage(entry: ViewerImage) {
  if (entry !== pendingImage.value) return
  clearDisplayedImage()
  displayedImage.value = entry
  pendingImage.value = undefined
  viewerInstance.value = entry.viewer
  flipHorizontalState.value = 1
  flipVerticalState.value = 1
  loading.value = false
}

async function loadImageBlob(url: string, image: FileInfo | undefined, signal: AbortSignal) {
  try {
    let blob: Blob
    const localPath = image?.localFile
    if (localPath && window.electronAPI?.fs?.readFileBytes) {
      const result = await window.electronAPI.fs.readFileBytes(localPath)
      if (!result.success || !result.data) throw new Error(result.message || 'Failed to read local image')
      blob = new Blob([result.data], { type: image?.mimeType || 'application/octet-stream' })
    } else {
      const response = await fetch(url, { signal })
      if (!response.ok) throw new Error(`Image request failed: ${response.status}`)
      blob = await response.blob()
    }
    if (signal.aborted) return
    pendingImage.value = { url: URL.createObjectURL(blob), name: image?.name || '' }
  } catch (error) {
    if (signal.aborted) return
    console.error('Failed to load image as blob:', error)
    handleImageError()
  }
}

function onViewerInited(entry: ViewerImage, viewer: InlineViewer) {
  entry.viewer = viewer
  if (entry === displayedImage.value) viewerInstance.value = viewer
}

// v-viewer 操作方法
const zoomIn = () => {
  if (viewerInstance.value) {
    viewerInstance.value.zoom(0.1)
  }
  emit('zoom-in')
}

const zoomOut = () => {
  if (viewerInstance.value) {
    viewerInstance.value.zoom(-0.1)
  }
  emit('zoom-out')
}

const resetZoom = () => {
  if (viewerInstance.value) {
    viewerInstance.value.reset()
  }
  emit('zoom-reset')
}

const rotateLeft = () => {
  if (viewerInstance.value) {
    viewerInstance.value.rotate(-90)
  }
  emit('rotate-left')
}

const rotateRight = () => {
  if (viewerInstance.value) {
    viewerInstance.value.rotate(90)
  }
  emit('rotate-right')
}

const flipHorizontal = () => {
  if (viewerInstance.value) {
    flipHorizontalState.value *= -1
    viewerInstance.value.scaleX(flipHorizontalState.value)
  }
}

const flipVertical = () => {
  if (viewerInstance.value) {
    flipVerticalState.value *= -1
    viewerInstance.value.scaleY(flipVerticalState.value)
  }
}

const reset = () => {
  if (viewerInstance.value) {
    viewerInstance.value.reset()
    // 重置翻转状态
    flipHorizontalState.value = 1
    flipVerticalState.value = 1
  }
}

const toggleFullscreen = () => {
  if (viewerInstance.value) {
    viewerInstance.value.full()
  }
  emit('toggle-fullscreen')
}

// 窗口退出全屏时，同步退出 ViewerJS 的内嵌全屏模式
const handleDocumentFullscreenChange = () => {
  if (!document.fullscreenElement && viewerInstance.value?.fulled) {
    viewerInstance.value.exit?.()
  }
}

onMounted(() => {
  document.addEventListener('fullscreenchange', handleDocumentFullscreenChange)

  resizeObserver = new ResizeObserver(() => {
    cancelAnimationFrame(resizeFrame)
    resizeFrame = requestAnimationFrame(() => viewerInstance.value?.resize?.())
  })
  if (viewerContainerRef.value) {
    resizeObserver.observe(viewerContainerRef.value)
  }
})

onUnmounted(() => {
  document.removeEventListener('fullscreenchange', handleDocumentFullscreenChange)
  resizeObserver?.disconnect()
  cancelAnimationFrame(resizeFrame)
  clearPendingImage()
  clearDisplayedImage()
})

watch([imageUrl, () => props.image?.id], ([url], _, onCleanup) => {
  clearPendingImage()
  loading.value = Boolean(url)
  error.value = false
  if (!url) {
    clearDisplayedImage()
    return
  }

  const controller = new AbortController()
  onCleanup(() => controller.abort())
  void loadImageBlob(url, props.image, controller.signal)
}, { immediate: true })

</script>

<style scoped>
:deep(.viewer-container) {
  background: transparent !important;
  height: 100% !important;
}

:deep(.viewer-canvas) {
  background: transparent !important;
}

:deep(.viewer-canvas > img) {
  border-radius: 0.5rem;
  object-fit: contain;
}

:deep(.viewer-backdrop) {
  background: rgba(0, 0, 0, 0.8) !important;
}

:deep(.viewer-container.viewer-fixed) {
  background: rgba(0, 0, 0, 0.9) !important;
}
</style>
