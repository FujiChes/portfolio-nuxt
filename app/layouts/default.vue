<script setup>
const route = useRoute()
const requestUrl = import.meta.client ? null : useRequestURL()

const canonicalUrl = computed(() => {
  const origin = import.meta.client
    ? window.location.origin
    : requestUrl.origin

  return `${origin}${route.fullPath}`
})

useHead({
  link: [
    { rel: 'canonical', href: canonicalUrl }
  ]
})
</script>

<template>
  <div class="min-h-screen bg-[#0a0a0a]">
    <Appsidebar />
    <main class="lg:ml-20 pb-16 lg:pb-0 min-h-screen">
      <AppNavbar />
      <slot />
    </main>
    <Cursorglow />
  </div>
</template>