
<script setup>
import {
  ref,
  watch,
  nextTick,
  onMounted,
  onBeforeUnmount
} from 'vue'
import { X, ExternalLink } from '@lucide/vue'

const props = defineProps({
  open: { type: Boolean, default: false },
  image: { type: String, default: '' },
  alt: { type: String, default: 'Preview' },
  title: { type: String, default: '' },
  subtitle: { type: String, default: '' },
  link: { type: String, default: '' },
  linkLabel: { type: String, default: 'View' }
})

const emit = defineEmits(['close'])

const box = ref(null)
const closeButton = ref(null)
let animationInstance = null
let previouslyFocusedElement = null

// Animate the modal when it opens.
watch(
  () => props.open,
  async (isOpen) => {
    if (!isOpen) {
      if (previouslyFocusedElement?.isConnected) {
        previouslyFocusedElement.focus()
      }
      previouslyFocusedElement = null
      return
    }

    previouslyFocusedElement = import.meta.client ? document.activeElement : null
    await nextTick()

    if (!box.value) return

    if (import.meta.client) {
      closeButton.value?.focus()
    }

    try {
      const module = await import('animejs/lib/anime.es.js')
      const anime = module.default

      animationInstance?.pause()

      animationInstance = anime({
        targets: box.value,
        opacity: [0, 1],
        scale: [0.9, 1],
        duration: 400,
        easing: 'easeOutExpo'
      })

    } catch (error) {
      console.warn('Modal animation unavailable:', error)

      // The modal should remain visible without animation.
      box.value.style.opacity = '1'
      box.value.style.transform = 'none'
    }
  }
)

function onKey(event) {
  if (!props.open) return

  if (event.key === 'Escape') {
    event.preventDefault()
    emit('close')
    return
  }

  if (event.key !== 'Tab' || !box.value) return

  const focusable = box.value.querySelectorAll(
    'a[href], button:not([disabled]), [tabindex]:not([tabindex="-1"])'
  )
  const first = focusable[0]
  const last = focusable[focusable.length - 1]

  if (!first) {
    event.preventDefault()
    box.value.focus()
  } else if (event.shiftKey && (document.activeElement === first || !box.value.contains(document.activeElement))) {
    event.preventDefault()
    last.focus()
  } else if (!event.shiftKey && (document.activeElement === last || !box.value.contains(document.activeElement))) {
    event.preventDefault()
    first.focus()
  }
}

onMounted(() => {
  document.addEventListener('keydown', onKey)
})

onBeforeUnmount(() => {
  document.removeEventListener('keydown', onKey)
  animationInstance?.pause()
})
</script>

<template>
  <div
    id="cert-modal"
    class="modal"
    :class="{ open, 'modal-open': open }"
    :aria-hidden="!open"
    @click.self="emit('close')"
  >
    <div
      ref="box"
      class="modal-box"
      role="dialog"
      aria-modal="true"
      :aria-label="title || 'Image preview'"
      tabindex="-1"
    >
      <button
        ref="closeButton"
        type="button"
        class="close-btn"
        aria-label="Close preview"
        @click="emit('close')"
      >
        <X class="h-5 w-5" aria-hidden="true" />
      </button>

      <img
        v-if="image"
        :src="image"
        :alt="alt"
      >

      <div class="modal-content">
        <div class="flex items-center justify-between gap-4 flex-wrap">
          <div>
            <h3 class="text-white text-xl font-bold">
              {{ title }}
            </h3>

            <p class="text-gray-500 text-sm mt-1">
              {{ subtitle }}
            </p>
          </div>

          <a
            v-if="link"
            :href="link"
            target="_blank"
            rel="noopener noreferrer"
            class="border border-yellow-400/30 text-yellow-400 hover:bg-yellow-400/10 transition px-4 py-2 rounded-xl text-sm"
          >
            {{ linkLabel }}
            <ExternalLink class="ml-1 inline h-4 w-4" aria-hidden="true" />
          </a>
        </div>
      </div>
    </div>
  </div>
</template>
