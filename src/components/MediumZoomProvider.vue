<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

interface PreviewImage {
  src: string
  alt: string
}

const containerRef = ref<HTMLElement | null>(null)
const isOpen = ref(false)
const images = ref<PreviewImage[]>([])
const currentIndex = ref(0)

// Transform state for zoom & pan (PC + Mobile)
const scale = ref(1)
const translateX = ref(0)
const translateY = ref(0)
const isDragging = ref(false)

let dragStartX = 0
let dragStartY = 0
let dragOriginX = 0
let dragOriginY = 0
let pinchStartDist = 0
let pinchStartScale = 1
let touchSwipeStartX = 0
let touchSwipeStartY = 0
let lastTapTime = 0
let prevBodyOverflow = ''

const currentImage = computed(() => images.value[currentIndex.value] || null)
const hasMultiple = computed(() => images.value.length > 1)

const imgStyle = computed(() => ({
  transform: `translate3d(${translateX.value}px, ${translateY.value}px, 0) scale(${scale.value})`,
  transition: isDragging.value ? 'none' : 'transform 0.18s ease-out',
  cursor: scale.value > 1 ? (isDragging.value ? 'grabbing' : 'grab') : 'zoom-in',
}))

function resetTransform() {
  scale.value = 1
  translateX.value = 0
  translateY.value = 0
  isDragging.value = false
}

function collectImages(): HTMLImageElement[] {
  if (!containerRef.value)
    return []
  return Array.from(containerRef.value.querySelectorAll('img')).filter((img) => {
    if (img.classList.contains('no-zoom'))
      return false
    if (img.closest('a'))
      return false
    return Boolean(img.currentSrc || img.src)
  })
}

function openPreview(targetImg: HTMLImageElement) {
  const els = collectImages()
  if (!els.length)
    return
  const idx = els.indexOf(targetImg)
  if (idx === -1)
    return
  images.value = els.map(el => ({
    src: el.currentSrc || el.src,
    alt: el.alt || '',
  }))
  currentIndex.value = idx
  resetTransform()
  prevBodyOverflow = document.body.style.overflow
  document.body.style.overflow = 'hidden'
  isOpen.value = true
}

function closePreview() {
  if (!isOpen.value)
    return
  isOpen.value = false
  resetTransform()
  document.body.style.overflow = prevBodyOverflow
}

function prevImage() {
  if (!hasMultiple.value)
    return
  currentIndex.value = (currentIndex.value - 1 + images.value.length) % images.value.length
  resetTransform()
}

function nextImage() {
  if (!hasMultiple.value)
    return
  currentIndex.value = (currentIndex.value + 1) % images.value.length
  resetTransform()
}

function toggleZoom() {
  if (scale.value > 1.05) {
    resetTransform()
  }
  else {
    scale.value = 2.2
    translateX.value = 0
    translateY.value = 0
  }
}

function handleContainerClick(e: MouseEvent) {
  const target = e.target as HTMLElement | null
  if (!target || target.tagName !== 'IMG')
    return
  const img = target as HTMLImageElement
  if (img.classList.contains('no-zoom') || img.closest('a'))
    return
  e.preventDefault()
  openPreview(img)
}

function handleWheel(e: WheelEvent) {
  e.preventDefault()
  const delta = e.deltaY < 0 ? 0.25 : -0.25
  const next = Math.min(4, Math.max(1, Number((scale.value + delta).toFixed(2))))
  scale.value = next
  if (next === 1) {
    translateX.value = 0
    translateY.value = 0
  }
}

function handleMouseDown(e: MouseEvent) {
  if (scale.value <= 1)
    return
  e.preventDefault()
  isDragging.value = true
  dragStartX = e.clientX
  dragStartY = e.clientY
  dragOriginX = translateX.value
  dragOriginY = translateY.value
}

function handleMouseMove(e: MouseEvent) {
  if (!isDragging.value)
    return
  translateX.value = dragOriginX + (e.clientX - dragStartX)
  translateY.value = dragOriginY + (e.clientY - dragStartY)
}

function handleMouseUp() {
  isDragging.value = false
}

function getTouchDistance(t1: Touch, t2: Touch) {
  const dx = t1.clientX - t2.clientX
  const dy = t1.clientY - t2.clientY
  return Math.hypot(dx, dy)
}

function handleTouchStart(e: TouchEvent) {
  if (e.touches.length === 2) {
    isDragging.value = true
    pinchStartDist = getTouchDistance(e.touches[0], e.touches[1])
    pinchStartScale = scale.value
  }
  else if (e.touches.length === 1) {
    const now = Date.now()
    if (now - lastTapTime < 280) {
      e.preventDefault()
      toggleZoom()
      lastTapTime = 0
      return
    }
    lastTapTime = now
    touchSwipeStartX = e.touches[0].clientX
    touchSwipeStartY = e.touches[0].clientY
    if (scale.value > 1) {
      isDragging.value = true
      dragStartX = e.touches[0].clientX
      dragStartY = e.touches[0].clientY
      dragOriginX = translateX.value
      dragOriginY = translateY.value
    }
  }
}

function handleTouchMove(e: TouchEvent) {
  if (e.touches.length === 2 && pinchStartDist > 0) {
    e.preventDefault()
    const dist = getTouchDistance(e.touches[0], e.touches[1])
    const next = Math.min(4, Math.max(1, pinchStartScale * (dist / pinchStartDist)))
    scale.value = next
    if (next <= 1.01) {
      translateX.value = 0
      translateY.value = 0
    }
  }
  else if (e.touches.length === 1 && scale.value > 1 && isDragging.value) {
    e.preventDefault()
    translateX.value = dragOriginX + (e.touches[0].clientX - dragStartX)
    translateY.value = dragOriginY + (e.touches[0].clientY - dragStartY)
  }
}

function handleTouchEnd(e: TouchEvent) {
  if (e.touches.length === 0) {
    if (scale.value <= 1.05 && hasMultiple.value && e.changedTouches.length === 1) {
      const dx = e.changedTouches[0].clientX - touchSwipeStartX
      const dy = e.changedTouches[0].clientY - touchSwipeStartY
      if (Math.abs(dx) > 55 && Math.abs(dx) > Math.abs(dy) * 1.4) {
        if (dx < 0)
          nextImage()
        else
          prevImage()
      }
    }
    isDragging.value = false
    pinchStartDist = 0
  }
}

function handleKeydown(e: KeyboardEvent) {
  if (!isOpen.value)
    return
  if (e.key === 'Escape')
    closePreview()
  else if (e.key === 'ArrowLeft')
    prevImage()
  else if (e.key === 'ArrowRight')
    nextImage()
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('mousemove', handleMouseMove)
  window.addEventListener('mouseup', handleMouseUp)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('mousemove', handleMouseMove)
  window.removeEventListener('mouseup', handleMouseUp)
  if (isOpen.value)
    document.body.style.overflow = prevBodyOverflow
})
</script>

<template>
  <div ref="containerRef" class="image-preview-scope" @click="handleContainerClick">
    <slot />
  </div>

  <Teleport v-if="isOpen && currentImage" to="body">
    <div
      class="img-lightbox-overlay"
      role="dialog"
      aria-modal="true"
      @click.self="closePreview"
      @wheel.prevent="handleWheel"
      @touchstart="handleTouchStart"
      @touchmove="handleTouchMove"
      @touchend="handleTouchEnd"
    >
      <div class="img-lightbox-topbar">
        <span v-if="hasMultiple" class="img-lightbox-counter">
          {{ currentIndex + 1 }} / {{ images.length }}
        </span>
        <span v-else />
        <div class="img-lightbox-actions">
          <button
            type="button"
            class="img-lightbox-btn"
            aria-label="缩放"
            @click.stop="toggleZoom"
          >
            {{ scale > 1.05 ? '1:1' : '放大' }}
          </button>
          <button
            type="button"
            class="img-lightbox-btn img-lightbox-close"
            aria-label="关闭预览"
            @click.stop="closePreview"
          >
            ×
          </button>
        </div>
      </div>

      <button
        v-if="hasMultiple"
        type="button"
        class="img-lightbox-nav img-lightbox-prev"
        aria-label="上一张"
        @click.stop="prevImage"
      >
        ‹
      </button>

      <div class="img-lightbox-stage" @click.self="closePreview">
        <img
          :src="currentImage.src"
          :alt="currentImage.alt"
          class="img-lightbox-img"
          :style="imgStyle"
          draggable="false"
          @dblclick.stop="toggleZoom"
          @mousedown="handleMouseDown"
        >
      </div>

      <button
        v-if="hasMultiple"
        type="button"
        class="img-lightbox-nav img-lightbox-next"
        aria-label="下一张"
        @click.stop="nextImage"
      >
        ›
      </button>

      <div v-if="currentImage.alt" class="img-lightbox-caption" @click.stop>
        {{ currentImage.alt }}
      </div>
    </div>
  </Teleport>
</template>

<style>
.image-preview-scope img:not(.no-zoom) {
  cursor: zoom-in;
}

.image-preview-scope a img {
  cursor: pointer;
}

.img-lightbox-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(10, 10, 12, 0.92);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
  animation: imgLightboxFadeIn 0.16s ease-out;
}

@keyframes imgLightboxFadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.img-lightbox-topbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10002;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: max(14px, env(safe-area-inset-top)) 16px 12px;
  pointer-events: none;
}

.img-lightbox-counter {
  pointer-events: auto;
  padding: 5px 12px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.14);
  color: rgba(255, 255, 255, 0.92);
  font-size: 13px;
  font-variant-numeric: tabular-nums;
}

.img-lightbox-actions {
  pointer-events: auto;
  display: flex;
  align-items: center;
  gap: 8px;
}

.img-lightbox-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 36px;
  padding: 0 12px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.14);
  color: #fff;
  font-size: 13px;
  line-height: 1;
  cursor: pointer;
  transition: background 0.15s ease;
}

.img-lightbox-btn:hover {
  background: rgba(255, 255, 255, 0.24);
}

.img-lightbox-close {
  width: 36px;
  padding: 0;
  font-size: 22px;
}

.img-lightbox-stage {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 64px 56px 76px;
  box-sizing: border-box;
  overflow: hidden;
}

.img-lightbox-img {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 6px;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.45);
  will-change: transform;
}

.img-lightbox-nav {
  position: fixed;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10002;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.14);
  color: #fff;
  font-size: 28px;
  line-height: 1;
  cursor: pointer;
  transition: background 0.15s ease;
}

.img-lightbox-nav:hover {
  background: rgba(255, 255, 255, 0.26);
}

.img-lightbox-prev {
  left: 16px;
}

.img-lightbox-next {
  right: 16px;
}

.img-lightbox-caption {
  position: fixed;
  bottom: max(16px, env(safe-area-inset-bottom));
  left: 50%;
  transform: translateX(-50%);
  z-index: 10002;
  max-width: min(90vw, 760px);
  padding: 8px 16px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.6);
  color: rgba(255, 255, 255, 0.9);
  font-size: 13px;
  line-height: 1.5;
  text-align: center;
}

@media (max-width: 640px) {
  .img-lightbox-stage {
    padding: 58px 10px 72px;
  }

  .img-lightbox-nav {
    display: none;
  }

  .img-lightbox-caption {
    font-size: 12px;
    padding: 6px 12px;
  }
}
</style>
