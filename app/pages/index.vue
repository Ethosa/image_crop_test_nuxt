<template>
  <div
    class="flex flex-col gap-2 overflow-clip items-center justify-center w-full min-h-dvh bg-zinc-950 text-zinc-50 p-2"
    @dragenter="isOverWebsite = true"
    @dragleave="isOverWebsite = false"
  >
    <div
      class="relative flex items-center justify-center rounded-lg border-4 bg-zinc-900 w-fit border transition-all duration-300
             border-zinc-50/15 min-w-96 min-h-96"
      ref="dropZone"
      :class="{
        'border-dashed': isOverArea || isOverWebsite,
        'border-zinc-50/50': isOverArea
      }"
      @dragenter.stop="isOverArea = true"
      @dragleave.stop="isOverArea = false"
      @drop="handleFileDrop"
      @pointerdown="handlePointerDown"
      @pointermove="handlePointerMove"
      @pointerup="handlePointerUp"
    >
      <img
        :src="imageData"
        ref="srcImage"
        class="w-full max-w-96 max-h-96 object-center object-contain select-none pointer-events-none"
        v-show="imageData"
        :class="{
          'blur-md': isSelecting || isSelected
        }"
      >

      <svg
        class="absolute inset-0 w-full h-full z-50"
      >
        <mask id="highlight" class="mask-type-alpha fill-white ">
          <rect
            :x="calculatedCoords.left"
            :y="calculatedCoords.top"
            :width="calculatedCoords.width"
            :height="calculatedCoords.height"
          />
        </mask>
        <image
          :href="imageData"
          ref="srcImage"
          width="100%"
          height="100%"
          class="w-full max-w-96 max-h-96 object-center object-contain select-none pointer-events-none"
          v-show="imageData"
          mask="url(#highlight)"
        />
      </svg>

      
      <div
        class="absolute border-2 border-indigo-500/80 z-50"
        ref="highlightArea"
        v-show="isSelecting || isSelected"
        :style="highlightStyle"
      >
        <div
          class="absolute -translate-x-1/2 -translate-y-1/2 w-6 h-6 bg-indigo-500"
          @pointerdown.stop="startDragPoint($event, 'top-left')"
        />
        <div
          class="absolute right-0 translate-x-1/2 -translate-y-1/2 w-6 h-6 bg-indigo-500"
          @pointerdown.stop="startDragPoint($event, 'top-right')"
        />
        <div
          class="absolute bottom-0 -translate-x-1/2 translate-y-1/2 w-6 h-6 bg-indigo-500"
          @pointerdown.stop="startDragPoint($event, 'bottom-left')"
        />
        <div
          class="absolute bottom-0 right-0 translate-x-1/2 translate-y-1/2 w-6 h-6 bg-indigo-500"
          @pointerdown.stop="startDragPoint($event, 'bottom-right')"
        />
      </div>
    </div>
    <span class="">
      Координаты
    </span>
    <span>
      X: {{ Math.floor(calculatedCoords.left) }},
      Y: {{ Math.floor(calculatedCoords.top) }}
    </span>
    <span>
      X2: {{ Math.floor(calculatedCoords.left + calculatedCoords.width) }},
      Y2: {{ Math.floor(calculatedCoords.top + calculatedCoords.height) }}
    </span>
    <span>
      W: {{ Math.floor(calculatedCoords.width) }},
      H: {{ Math.floor(calculatedCoords.height) }}
    </span>
  </div>
</template>


<script setup lang="ts">

type DragAnchor = 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'

const coords = ref({
  left: 0,
  top: 0,
  width: 0,
  height: 0,
})

const dropZone = ref<HTMLElement | null>(null)
const srcImage = ref<HTMLElement | null>(null)
const imageData = ref<string | undefined>(undefined)
const highlightArea = ref<HTMLElement | null>(null)

const isOverWebsite = ref(false)
const isOverArea = ref(false)
const isSelecting = ref(false)
const isSelected = ref(false)

const dragAnchor = ref<DragAnchor | null>(null)
const isDragging = ref(false)


const calculatedCoords = computed(() => {
  const result = {
    left: coords.value.left,
    top: coords.value.top,
    width: coords.value.width,
    height: coords.value.height,
  }

  if (coords.value.width < 0) {
    result.left = coords.value.left - -coords.value.width
    result.width = -coords.value.width
  }

  if (coords.value.height < 0) {
    result.top = coords.value.top - -coords.value.height
    result.height = -coords.value.height
  }

  return result
})


const highlightStyle = computed(() => {
  const calculated = calculatedCoords.value
  const result = {
    left: `${calculated.left}px`,
    top: `${calculated.top}px`,
    width: `${calculated.width}px`,
    height: `${calculated.height}px`,
  }
  return result
})


function startDragPoint(ev: PointerEvent, anchor: DragAnchor) {
  isDragging.value = true
  dragAnchor.value = anchor
}

function stopDragPoint(ev: PointerEvent) {
  isDragging.value = false
}

function moveDragPoint(ev: PointerEvent) {
  if (!isDragging.value)
    return

  switch (dragAnchor.value) {
    case 'top-left':
      coords.value.left += ev.movementX
      coords.value.top += ev.movementY
      coords.value.width -= ev.movementX
      coords.value.height -= ev.movementY
    
      if (coords.value.width < 10)
        coords.value.width = 10
      if (coords.value.height < 10)
        coords.value.height = 10
      break;
    case 'top-right':
      coords.value.top += ev.movementY
      coords.value.width += ev.movementX
      coords.value.height -= ev.movementY
    
      if (coords.value.width < 10) {
        coords.value.width = 10
        coords.value.left += ev.movementX
      }
      if (coords.value.height < 10)
        coords.value.height = 10
      break;
    case 'bottom-left':
      coords.value.left += ev.movementX
      coords.value.width -= ev.movementX
      coords.value.height += ev.movementY
    
      if (coords.value.width < 10)
        coords.value.width = 10
      if (coords.value.height < 10) {
        coords.value.height = 10
        coords.value.top += ev.movementY
      }
      break;
    case 'bottom-right':
      coords.value.width += ev.movementX
      coords.value.height += ev.movementY
    
      if (coords.value.width < 10) {
        coords.value.width = 10
        coords.value.left += ev.movementX
      }
      if (coords.value.height < 10) {
        coords.value.height = 10
        coords.value.top += ev.movementY
      }
      break;
  }
}


function handlePointerDown(ev: PointerEvent) {
  if (!srcImage.value)
    return
  const rect = srcImage.value.getBoundingClientRect()
  coords.value.left = ev.clientX - rect.left
  coords.value.top = ev.clientY - rect.top
  coords.value.width = 0
  coords.value.height = 0
  isSelecting.value = true
  isSelected.value = false
}

function handlePointerUp(ev: PointerEvent) {
  isSelecting.value = false
  isSelected.value = true
}

function handlePointerMove(ev: PointerEvent) {
  if (!srcImage.value || !isSelecting.value)
    return
  const rect = srcImage.value.getBoundingClientRect()
  coords.value.width = ev.clientX - rect.left - coords.value.left
  coords.value.height = ev.clientY - rect.top - coords.value.top
}


function handleFileDrop(e: DragEvent) {
  isOverArea.value = false
  isOverWebsite.value = false
  imageData.value = URL.createObjectURL(e.dataTransfer?.files[0]!)
}


function abortDrop(ev: DragEvent) {
  ev.preventDefault()
  if (ev.dataTransfer && !dropZone.value?.contains(ev.target as Element))
    ev.dataTransfer.dropEffect = 'none'
}


onMounted(() => {
  window.addEventListener('drop', abortDrop)
  window.addEventListener('dragover', abortDrop)
  window.addEventListener('dragstart', abortDrop)

  window.addEventListener('pointermove', moveDragPoint)
  window.addEventListener('pointerup', stopDragPoint)
})
onBeforeUnmount(() => {
  window.removeEventListener('drop', abortDrop)
  window.removeEventListener('dragover', abortDrop)
  window.removeEventListener('dragstart', abortDrop)

  window.removeEventListener('pointermove', moveDragPoint)
  window.removeEventListener('pointerup', stopDragPoint)
})


</script>
