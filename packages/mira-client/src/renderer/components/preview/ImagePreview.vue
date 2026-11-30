<template>
  <div class="image-preview-view bg-muted h-screen flex flex-col text-[13px]">
    <!-- 顶部工具栏 -->
    <PreviewHeader :file-info="controller.currentImage.value || {}" :is-tab="props.isTab" @close-tab="$emit('close-tab')">
      <template #right-actions>
        <button class="flex h-9 w-9 items-center justify-center rounded-full hover:bg-muted">
          <span class="material-symbols-outlined text-muted-foreground">more_horiz</span>
        </button>
      </template>
    </PreviewHeader>

    <!-- 主内容区域 -->
    <div class="flex flex-grow overflow-hidden">
      <!-- 桌面端：缩略图与查看器为一个整体，仅右侧信息栏可拖拽 -->
      <ResizablePanelGroup v-if="!isMobile" direction="horizontal" auto-save-id="image-preview-layout-v2"
        class="flex-1 min-w-0">
        <ResizablePanel :default-size="76" :min-size="65" class="relative flex min-w-0">
          <ImageThumbnailListComponent v-bind="thumbnailBindings" class="h-full border-r border-border ms-2" />

          <div class="relative flex min-w-0 flex-1 flex-col">
            <ImageViewerComponent v-bind="viewerBindings" />

            <!-- 底部状态栏 -->
            <footer
              class="flex h-10 flex-shrink-0 items-center justify-between gap-4 border-t border-border bg-background px-6 text-xs text-muted-foreground">
              <!-- 左侧：全部元信息文本（始终靠左显示） -->
              <div class="flex min-w-0 items-center space-x-4 truncate">
                <span>{{ $t('preview.imagePreview.dimensions') }}: {{ controller.currentImage.value?.metadata?.width || 0
                  }}x{{ controller.currentImage.value?.metadata?.height || 0 }}</span>
                <span>{{ $t('preview.imagePreview.size') }}: {{ formatFileSize(controller.currentImage.value?.size)
                  }}</span>
                <span>{{ $t('preview.imagePreview.format') }}: {{ getFileFormat(controller.currentImage.value?.name)
                  }}</span>
                <span>{{ $t('preview.imagePreview.createdAt') }}: {{ formatDate(controller.currentImage.value?.createdAt)
                  }}</span>
              </div>
              <div class="flex flex-shrink-0 items-center space-x-4">
                <span>{{ controller.currentImageIndex.value + 1 }} / {{ controller.imageItems.value.length }}</span>
                <button class="flex h-7 w-7 items-center justify-center rounded-full hover:bg-muted"
                  :disabled="controller.currentImageIndex.value === 0" @click="controller.previousImage">
                  <span class="material-symbols-outlined text-muted-foreground">navigate_before</span>
                </button>
                <button class="flex h-7 w-7 items-center justify-center rounded-full hover:bg-muted"
                  :disabled="controller.currentImageIndex.value === controller.imageItems.value.length - 1"
                  @click="controller.nextImage">
                  <span class="material-symbols-outlined text-muted-foreground">navigate_next</span>
                </button>
              </div>
            </footer>
          </div>
        </ResizablePanel>

        <!-- 分隔描边：点击（非拖拽）切换右侧栏 -->
        <ResizableHandle v-on="rightHandleToggle"
          class="group/handle relative w-3 cursor-pointer bg-transparent transition-colors hover:bg-primary/5 after:absolute after:inset-y-0 after:left-1/2 after:w-0.5 after:-translate-x-1/2 after:bg-transparent hover:after:bg-primary/40" />

        <!-- 右侧信息面板（可折叠） -->
        <ResizablePanel ref="rightPanelRef" :default-size="rightPanelDefaultSize" :min-size="18" :max-size="35"
          :collapsed-size="0" collapsible @collapse="isRightCollapsed = true" @expand="isRightCollapsed = false">
          <ImageInfoComponent v-bind="infoBindings" class="h-full" />
        </ResizablePanel>
      </ResizablePanelGroup>

      <!-- 移动端：仅中间查看器（侧栏改抽屉，左右浮动按钮切换） -->
      <div v-else class="relative flex flex-grow flex-col">
        <!-- 左侧栏切换按钮（垂直居中） -->
        <button
          class="absolute left-0 top-1/2 z-20 flex h-[50px] w-8 -translate-y-1/2 items-center justify-center rounded-r-md border border-l-0 border-border/60 bg-background/70 text-muted-foreground shadow-sm backdrop-blur-md transition-colors hover:bg-background hover:text-primary"
          :class="showLeftSidebar ? 'opacity-60 hover:opacity-100' : 'opacity-100'" :title="$t('preview.toggleSidebar')"
          @click="toggleLeftSidebar">
          <span class="material-icons">{{ showLeftSidebar ? 'chevron_left' : 'chevron_right' }}</span>
        </button>

        <ImageViewerComponent v-bind="viewerBindings" />

        <!-- 右侧栏切换按钮（垂直居中） -->
        <button
          class="absolute right-0 top-1/2 z-20 flex h-[50px] w-8 -translate-y-1/2 items-center justify-center rounded-l-md border border-r-0 border-border/60 bg-background/70 text-muted-foreground shadow-sm backdrop-blur-md transition-colors hover:bg-background hover:text-primary"
          :class="showRightSidebar ? 'opacity-60 hover:opacity-100' : 'opacity-100'"
          :title="$t('preview.toggleSidebar')" @click="toggleRightSidebar">
          <span class="material-icons">{{ showRightSidebar ? 'chevron_right' : 'chevron_left' }}</span>
        </button>

        <!-- 底部状态栏（移动端精简） -->
        <footer
          class="flex h-10 flex-shrink-0 items-center justify-between border-t border-border bg-background px-4 text-xs text-muted-foreground">
          <span>{{ controller.currentImageIndex.value + 1 }} / {{ controller.imageItems.value.length }}</span>
          <div class="flex items-center space-x-2">
            <button class="flex h-7 w-7 items-center justify-center rounded-full hover:bg-muted"
              :disabled="controller.currentImageIndex.value === 0" @click="controller.previousImage">
              <span class="material-symbols-outlined text-muted-foreground">navigate_before</span>
            </button>
            <button class="flex h-7 w-7 items-center justify-center rounded-full hover:bg-muted"
              :disabled="controller.currentImageIndex.value === controller.imageItems.value.length - 1"
              @click="controller.nextImage">
              <span class="material-symbols-outlined text-muted-foreground">navigate_next</span>
            </button>
          </div>
        </footer>
      </div>

      <!-- 移动端：左侧缩略图抽屉（宽度自适应内容） -->
      <Sheet v-if="isMobile" v-model:open="leftDrawerOpen">
        <SheetContent side="left" class="w-auto gap-0 p-0">
          <SheetTitle class="sr-only">{{ $t('preview.toggleSidebar') }}</SheetTitle>
          <ImageThumbnailListComponent v-bind="thumbnailBindings" class="h-full" />
        </SheetContent>
      </Sheet>

      <!-- 移动端：右侧信息抽屉 -->
      <Sheet v-if="isMobile" v-model:open="rightDrawerOpen">
        <SheetContent side="right" class="w-[85%] max-w-[340px] gap-0 p-0">
          <SheetTitle class="sr-only">{{ $t('preview.toggleSidebar') }}</SheetTitle>
          <ImageInfoComponent v-bind="infoBindings" class="h-full" />
        </SheetContent>
      </Sheet>

      <!-- 裁切对话框：确认后替换源文件 -->
      <ImageCropDialog v-model:open="cropDialogOpen" :image="controller.currentImage.value"
        :cache-key="controller.imageCacheKey.value" @cropped="handleCropped" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import {
  ResizablePanelGroup,
  ResizablePanel,
  ResizableHandle,
} from '@/components/ui/resizable'
import { Sheet, SheetContent, SheetTitle } from '@/components/ui/sheet'
import ImageThumbnailListComponent from '../business/ImageThumbnailListComponent.vue'
import ImageViewerComponent from '../business/ImageViewerComponent.vue'
import ImageInfoComponent from '../business/ImageInfoComponent.vue'
import PreviewHeader from './PreviewHeader.vue'
import ImageCropDialog from './ImageCropDialog.vue'
import { useImagePreviewController } from '../../controllers/ImagePreviewController'
import { useCollapsibleSidebar } from '../../composables/useCollapsibleSidebar'
import { formatBytes as formatFileSize, formatDate } from '@renderer/utils'
import { getFileExtension as getExtFromName } from '@renderer/utils/fileUtils'

// 使用控制器
// fileInfo 仅在嵌入 FilePreviewView 时传入：侧边栏/搜索等入口没有 mediaStore
// 列表上下文，靠它提供当前文件，否则标题会显示「未知文件」
const props = defineProps<{ fileInfo?: any; isTab?: boolean }>()
defineEmits<{ 'close-tab': [] }>()
const controller = useImagePreviewController(() => props.fileInfo)

// 左侧缩略图栏：桌面端与查看器组成一个面板，移动端使用抽屉
const {
  isMobile,
  showSidebar: showLeftSidebar,
  toggleSidebar: toggleLeftSidebar,
  drawerOpen: leftDrawerOpen,
} = useCollapsibleSidebar()

// 右侧信息面板：同样可折叠 + 移动抽屉
const {
  showSidebar: showRightSidebar,
  toggleSidebar: toggleRightSidebar,
  panelRef: rightPanelRef,
  isCollapsed: isRightCollapsed,
  drawerOpen: rightDrawerOpen,
  handleToggle: rightHandleToggle,
  defaultSize: rightPanelDefaultSize,
} = useCollapsibleSidebar(24)

// 子组件绑定对象：桌面 inline 与移动抽屉共用，避免重复
const thumbnailBindings = computed(() => ({
  images: controller.imageItems.value,
  currentImageIndex: controller.currentImageIndex.value,
  cacheKey: controller.imageCacheKey.value,
  onImageSelect: (...args: any[]) => {
    ; (controller.handleImageSelect as (...a: any[]) => void)(...args)
    if (isMobile.value) showLeftSidebar.value = false
  },
}))
const viewerBindings = computed(() => ({
  image: controller.currentImage.value,
  cacheKey: controller.imageCacheKey.value,
  zoom: controller.zoom.value,
  rotation: controller.rotation.value,
  onZoomIn: controller.handleZoomIn,
  onZoomOut: controller.handleZoomOut,
  onZoomReset: controller.handleZoomReset,
  onRotateLeft: controller.handleRotateLeft,
  onRotateRight: controller.handleRotateRight,
  onToggleFullscreen: controller.handleToggleFullscreen,
  onCrop: () => { cropDialogOpen.value = true },
}))
const infoBindings = computed(() => ({
  image: controller.currentImage.value,
  cacheKey: controller.imageCacheKey.value,
  similarImages: controller.similarImages.value,
  onSearchSimilar: controller.handleSearchSimilar,
  onTagAdd: controller.handleTagAdd,
  onTagRemove: controller.handleTagRemove,
}))


const getFileFormat = (fileName?: string): string => {
  if (!fileName) return 'Unknown'
  return getExtFromName(fileName).toUpperCase() || 'Unknown'
}

// 裁切：对话框状态 + 确认后本地更新元信息并刷新预览
const cropDialogOpen = ref(false)
const handleCropped = (payload: { width: number; height: number; size: number }) => {
  const image = controller.currentImage.value
  if (image) {
    image.size = payload.size
    if (!image.metadata) image.metadata = {}
    image.metadata.width = payload.width
    image.metadata.height = payload.height
  }
  // 服务端 file::updated 会异步刷新列表数据；立即 bump 让预览大图加载新内容
  controller.imageCacheKey.value = Date.now()
}

// 键盘快捷键支持
const handleKeyPress = (event: KeyboardEvent) => {
  switch (event.key) {
    case 'ArrowLeft':
      controller.previousImage()
      break
    case 'ArrowRight':
      controller.nextImage()
      break
    case 'Escape':
      controller.closePreview()
      break
    case '+':
    case '=':
      controller.handleZoomIn()
      break
    case '-':
      controller.handleZoomOut()
      break
    case '0':
      controller.handleZoomReset()
      break
    case 'f':
    case 'F':
      controller.handleToggleFullscreen()
      break
  }
}

onMounted(() => {
  document.addEventListener('keydown', handleKeyPress)
  // 初始化相似图片搜索
  controller.handleSearchSimilar()
  // 预加载相邻图片
  controller.preloadAdjacentImages()

  // 注释掉自动打开v-viewer，现在使用内嵌的ImageViewerComponent
  // setTimeout(() => {
  //   controller.openWithViewer()
  // }, 300) // 延迟300ms确保组件完全加载
})

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeyPress)
})
</script>

<style scoped>
.material-icons,
.material-symbols-outlined {
  font-size: 18px;
}

.material-symbols-outlined.text-sm {
  font-size: 16px;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

button:disabled:hover {
  background-color: inherit;
}
</style>
