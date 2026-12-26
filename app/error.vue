
<script setup>
import { House } from '@lucide/vue'

const props = defineProps({
  error: {
    type: Object,
    default: () => ({})
  }
})

const statusCode = computed(() => {
  const code = Number(props.error?.statusCode ?? props.error?.status)
  return Number.isInteger(code) && code > 0 ? code : 500
})

const errorTitle = computed(() => statusCode.value === 404
  ? 'Oops! Page Not Found.'
  : statusCode.value >= 500
    ? 'Something went wrong.'
    : 'Unable to complete your request.')

const errorDescription = computed(() => statusCode.value === 404
  ? "The page you're looking for doesn't exist or may have been moved."
  : 'An unexpected error occurred. Please try again or return to the home page.')

useSeoMeta({
  title: computed(() => `${statusCode.value} | ${errorTitle.value} - Chester Besin`),
  description: computed(() => errorDescription.value),
  ogTitle: computed(() => `${statusCode.value} | ${errorTitle.value} - Chester Besin`),
  ogDescription: computed(() => errorDescription.value),
  ogImage: '/Images/profile4.jpg',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterImage: '/Images/profile4.jpg'
})

const goHome = () => {
  clearError({ redirect: '/' })
}
</script>

<template>
  <main class="min-h-screen bg-[#0a0a0a] flex items-center justify-center relative overflow-hidden px-6">

    <!-- Background grid -->
    <div class="absolute inset-0 opacity-20 pointer-events-none"
      style="background-image: linear-gradient(#ffffff0a 1px, transparent 1px), linear-gradient(90deg, #ffffff0a 1px, transparent 1px); background-size: 50px 50px;">
    </div>

    <!-- Yellow glow -->
    <div class="absolute w-96 h-96 bg-yellow-400/10 rounded-full blur-[130px] -top-40 -left-40"></div>
    <div class="absolute w-96 h-96 bg-yellow-400/10 rounded-full blur-[130px] -bottom-40 -right-40"></div>

    <div class="relative z-10 text-center max-w-2xl">

      <p class="text-yellow-400 text-xs font-bold uppercase tracking-[0.4em] mb-8">
        CHESTER BESIN · PORTFOLIO
      </p>

      <h1 class="text-[140px] md:text-[220px] font-black leading-none tracking-tighter text-white">
        {{ statusCode }}
      </h1>

      <h2 class="text-white text-3xl md:text-4xl font-bold mt-6 mb-5">
        {{ errorTitle }}
      </h2>

      <p class="text-gray-400 text-base md:text-lg leading-relaxed mb-10">
        {{ errorDescription }}
      </p>

      <button
        @click="goHome"
        class="bg-yellow-400 hover:bg-yellow-300 text-black px-8 py-4 rounded-xl font-bold text-xs uppercase tracking-widest transition duration-300 hover:-translate-y-1 hover:shadow-lg hover:shadow-yellow-400/20"
      >
        <House class="mr-2 inline h-4 w-4" aria-hidden="true" />
        Back to Home
      </button>

      <div class="mt-20 border-t border-white/10 pt-7">
        <p class="text-gray-600 text-xs uppercase tracking-widest">
          © 2026 Chester Besin. All Rights Reserved.
        </p>
      </div>

    </div>
  </main>
</template>
