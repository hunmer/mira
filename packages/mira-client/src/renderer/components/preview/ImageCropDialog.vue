<template>
  <Dialog :open="open" @update:open="handleOpenChange">
    <DialogContent class="sm:max-w-[760px] grid-rows-[auto_auto_minmax(0,1fr)_auto] max-h-[90vh] overflow-hidden">
      <DialogHeader>
        <DialogTitle>{{ $t('preview.imagePreview.cropTitle') }}</DialogTitle>
        <DialogDescription>{{ image?.name }}</DialogDescription>
      </DialogHeader>

      <div class="flex flex-wrap items-center gap-1">
        <Button
          v-for="preset in aspectPresets"
          :key="preset.key"
          :variant="activeAspect === preset.key ? 'default' : 'outline'"
          size="sm"
          class="h-7 px-2.5 text-xs"
          :disabled="!imageUrl"
          @click="applyAspect(preset)"
        >
          {{ preset.label }}
        </Button>
      </div>

      <div class="relative h-[420px] min-h-0 overflow-hidden rounded-md border bg-muted/30">
        <div v-if="loadFailed" class="flex h-full w-full flex-col items-center justify-center gap-2 text-muted-foreground">
          <span class="material-symbols-outlined text-3xl">error</span>
          <span>{{ $t('preview.imagePreview.cropLoadFailed') }}</span>
        </div>
        <!-- cropperjs 会把这张 img 替换成画布容器 -->
        <img v-else-if="imageUrl" ref="imageElRef" :src="imageUrl" class="block max-w-full" alt="crop-source" />
        <div v-else class="flex h-full w-full items-center justify-center">
          <div class="h-8 w-8 animate-spin rounded-full border-b-2 border-primary"></div>
        </div>
      </div>

      <DialogFooter class="sm:justify-between">
        <div class="flex min-w-0 flex-wrap items-center gap-2 text-xs text-muted-foreground">
          <div class="flex items-center gap-1.5">
            <Input
              v-model.number="cropW"
              type="number"
              min="1"
              :placeholder="$t('preview.imagePreview.cropWidth')"
              class="h-7 w-[4.5rem] text-xs"
              :disabled="!imageUrl"
              @change="applySizeFromInputs('w')"
            />
            <span>×</span>
            <Input
              v-model.number="cropH"
              type="number"
              min="1"
              :placeholder="$t('preview.imagePreview.cropHeight')"
              class="h-7 w-[4.5rem] text-xs"
              :disabled="!imageUrl"
              @change="applySizeFromInputs('h')"
            />
            <span>px</span>
          </div>
          <div class="flex gap-1">
            <Button variant="ghost" size="icon-sm" :title="$t('preview.imagePreview.cropZoomOut')" @click="cropperRef?.zoom(-0.1)">
              <ZoomOut />
            </Button>
            <Button variant="ghost" size="icon-sm" :title="$t('preview.imagePreview.cropZoomIn')" @click="cropperRef?.zoom(0.1)">
              <ZoomIn />
            </Button>
          </div>
        </div>
        <div class="flex flex-shrink-0 justify-end gap-2">
          <Button variant="outline" :disabled="!imageUrl || copying" @click="copyCropToClipboard">
            <Copy class="size-4" />
            {{ copying ? $t('preview.imagePreview.cropCopying') : $t('preview.imagePreview.cropCopy') }}
          </Button>
          <Button variant="outline" :disabled="saving" @click="handleOpenChange(false)">
            {{ $t('preview.imagePreview.cropCancel') }}
          </Button>
          <Button :disabled="!imageUrl || saving" @click="applyCrop">
            {{ saving ? $t('preview.imagePreview.cropSaving') : $t('preview.imagePreview.cropConfirm') }}
          </Button>
        </div>
      </DialogFooter>
    </DialogContent>
  </Dialog>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref, shallowRef, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { Copy, ZoomIn, ZoomOut } from '@lucide/vue'
import Cropper from 'cropperjs'
import 'cropperjs/dist/cropper.css'
import { toast } from 'vue-sonner'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Dialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import type { FileInfo } from '../../../shared/types'
import { miraSDKService } from '@renderer/services/MiraSDKService'
import { useLibraryStore } from '@renderer/stores/library'
import { getCroppableImageOutput, getCacheBustedPreviewImageSource } from '@renderer/utils/fileUtils'

const props = defineProps<{ open: boolean; image: FileInfo | null; cacheKey?: string | number }>()
const emit = defineEmits<{
  (event: 'update:open', value: boolean): void
  (event: 'cropped', payload: { width: number; height: number; size: number }): void
}>()

const { t } = useI18n()
const cropperRef = shallowRef<Cropper | null>(null)
const imageElRef = ref<HTMLImageElement>()
const imageUrl = ref('')
const loadFailed = ref(false)
const saving = ref(false)
const copying = ref(false)
const activeAspect = ref('free')
const cropW = ref<number>()
const cropH = ref<number>()
const libraryStore = useLibraryStore()
let objectUrl = ''

interface AspectPreset {
  key: string
  label: string
  ratio: number | null
}

const aspectPresets = computed<AspectPreset[]>(() => [
  { key: 'free', label: t('preview.imagePreview.cropFree'), ratio: null },
  { key: '1:1', label: '1:1', ratio: 1 },
  { key: '4:3', label: '4:3', ratio: 4 / 3 },
  { key: '3:4', label: '3:4', ratio: 3 / 4 },
  { key: '16:9', label: '16:9', ratio: 16 / 9 },
  { key: '9:16', label: '9:16', ratio: 9 / 16 },
  { key: '3:2', label: '3:2', ratio: 3 / 2 },
  { key: '2:3', label: '2:3', ratio: 2 / 3 },
])

const output = computed(() => getCroppableImageOutput(props.image?.name) || { outputType: 'png', mimeType: 'image/png' })

const destroyCropper = () => {
  cropperRef.value?.destroy()
  cropperRef.value = null
}

const releaseImage = () => {
  destroyCropper()
  if (objectUrl) URL.revokeObjectURL(objectUrl)
  objectUrl = ''
  imageUrl.value = ''
  activeAspect.value = 'free'
  cropW.value = undefined
  cropH.value = undefined
}

// 与 ImageViewerComponent 相同的加载策略：本地路径走 IPC 字节读取，远端走 fetch，
// 统一转 objectURL 避免跨域 canvas 污染
const loadSourceImage = async () => {
  loadFailed.value = false
  releaseImage()
  const image = props.image
  if (!image) return
  try {
    const url = getCacheBustedPreviewImageSource(image, props.cacheKey)
    let blob: Blob
    const localPath = image.localFile
    if (localPath && window.electronAPI?.fs?.readFileBytes) {
      const result = await window.electronAPI.fs.readFileBytes(localPath)
      if (!result.success || !result.data) throw new Error(result.message || 'Failed to read local image')
      blob = new Blob([result.data], { type: image.mimeType || 'application/octet-stream' })
    } else {
      if (!url) throw new Error('No image source')
      const response = await fetch(url)
      if (!response.ok) throw new Error(`Image request failed: ${response.status}`)
      blob = await response.blob()
    }
    objectUrl = URL.createObjectURL(blob)
    imageUrl.value = objectUrl
    await initCropper()
  } catch (error) {
    console.error('ImageCropDialog: failed to load source image:', error)
    loadFailed.value = true
  }
}

const initCropper = async () => {
  await nextTick()
  const imageEl = imageElRef.value
  if (!imageEl || !imageUrl.value) return
  destroyCropper()
  // cropperjs：crop 事件的 width/height 即原图像素，无需任何显示像素换算
  const options: Cropper.Options = {
    viewMode: 1,
    dragMode: 'move',
    autoCropArea: 0.8,
    background: true,
    crop(event: Cropper.CropEvent) {
      const { width, height } = event.detail
      if (Number.isFinite(width) && Number.isFinite(height) && width > 0 && height > 0) {
        cropW.value = Math.round(width)
        cropH.value = Math.round(height)
      }
    },
  }
  cropperRef.value = new Cropper(imageEl, options)
}

const handleOpenChange = (value: boolean) => {
  if (!value) releaseImage()
  emit('update:open', value)
}

watch(() => props.open, open => {
  if (open) void loadSourceImage()
  else releaseImage()
})
onBeforeUnmount(releaseImage)

const applyAspect = (preset: AspectPreset) => {
  activeAspect.value = preset.key
  cropperRef.value?.setAspectRatio(preset.ratio ?? NaN)
}

const applySizeFromInputs = (which: 'w' | 'h') => {
  if (!cropperRef.value) return
  let w = Number(cropW.value)
  let h = Number(cropH.value)
  if (!Number.isFinite(w) || !Number.isFinite(h) || w <= 0 || h <= 0) return
  // 比例预设下联动另一边
  const preset = aspectPresets.value.find(p => p.key === activeAspect.value)
  if (preset?.ratio != null) {
    if (which === 'w') h = w / preset.ratio
    else w = h * preset.ratio
  }
  cropW.value = Math.round(w)
  cropH.value = Math.round(h)
  cropperRef.value.setData({ width: w, height: h })
}

const canvasToBlob = (canvas: HTMLCanvasElement, type = 'image/png', quality?: number): Promise<Blob> =>
  new Promise((resolve, reject) => {
    canvas.toBlob(
      result => (result ? resolve(result) : reject(new Error('Failed to encode image'))),
      type,
      quality
    )
  })

const makeCoverPng = (source: HTMLCanvasElement | HTMLImageElement, maxSide = 1024): Promise<Blob> => {
  const sw = source instanceof HTMLImageElement ? source.naturalWidth : source.width
  const sh = source instanceof HTMLImageElement ? source.naturalHeight : source.height
  const scale = Math.min(1, maxSide / Math.max(sw, sh))
  if (scale === 1 && source instanceof HTMLCanvasElement) return canvasToBlob(source, 'image/png')
  const canvas = document.createElement('canvas')
  canvas.width = Math.max(1, Math.round(sw * scale))
  canvas.height = Math.max(1, Math.round(sh * scale))
  const ctx = canvas.getContext('2d')
  if (!ctx) return Promise.reject(new Error('Failed to get canvas context'))
  ctx.imageSmoothingEnabled = true
  if ('imageSmoothingQuality' in ctx) ctx.imageSmoothingQuality = 'high'
  ctx.drawImage(source, 0, 0, canvas.width, canvas.height)
  return canvasToBlob(canvas, 'image/png')
}

const getCroppedCanvas = () =>
  cropperRef.value?.getCroppedCanvas({ imageSmoothingEnabled: true, imageSmoothingQuality: 'high' }) ?? null

const copyCropToClipboard = async () => {
  if (!cropperRef.value) return
  copying.value = true
  try {
    const canvas = getCroppedCanvas()
    if (!canvas) throw new Error('Empty crop result')
    // 剪贴板标准格式是 PNG，按裁切原始分辨率导出
    const png = await canvasToBlob(canvas, 'image/png')
    await navigator.clipboard.write([new ClipboardItem({ 'image/png': png })])
    toast.success(t('preview.imagePreview.cropCopied'))
  } catch (error) {
    console.error('ImageCropDialog: failed to copy crop to clipboard:', error)
    toast.error(t('preview.imagePreview.cropCopyFailed'))
  } finally {
    copying.value = false
  }
}

const applyCrop = async () => {
  const image = props.image
  if (!image || !cropperRef.value) return
  const libraryId = image.libraryId || libraryStore.currentLibrary?.id
  if (!libraryId) {
    toast.error(t('preview.imagePreview.cropLibraryNotFound'))
    return
  }

  saving.value = true
  try {
    const canvas = getCroppedCanvas()
    if (!canvas) throw new Error('Empty crop result')

    // 裁切结果按源文件扩展名同格式导出，服务端按原 name 替换源文件；
    // 已知的新宽高随 metadata 直传，避免依赖 exiftool 重扫
    const width = canvas.width
    const height = canvas.height
    const blob = await canvasToBlob(
      canvas,
      output.value.mimeType,
      output.value.mimeType === 'image/png' ? undefined : 0.92
    )

    await miraSDKService.writeFile(libraryId, image.id, blob, {
      name: image.name,
      contentType: output.value.mimeType,
      silent: true,
      metadata: { width, height },
    })

    // best-effort 刷新缩略图：LibraryWatcher 只监听 add/unlink，服务端不会因替换
    // 自动重生成缩略图——用裁切图画一张 ≤1024 边长的 PNG 覆盖封面；失败仅告警不阻断
    try {
      await miraSDKService.setFileCover(libraryId, image.id, await makeCoverPng(canvas))
    } catch (coverError) {
      console.warn('ImageCropDialog: failed to refresh thumbnail after crop:', coverError)
    }

    toast.success(t('preview.imagePreview.cropSuccess'))
    emit('cropped', { width, height, size: blob.size })
    handleOpenChange(false)
  } catch (error) {
    console.error('ImageCropDialog: failed to apply crop:', error)
    toast.error(t('preview.imagePreview.cropFailed'))
  } finally {
    saving.value = false
  }
}
</script>

<style scoped>
.material-symbols-outlined {
  font-size: 24px;
}
</style>
