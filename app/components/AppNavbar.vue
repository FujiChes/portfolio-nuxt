<script setup>
const route = useRoute()

const pageNames = {
  '/': 'Home',
  '/about': 'About Me',
  '/stack': 'Tech Stack',
  '/certificates': 'Certificates',
  '/projects': 'Projects'
}

const currentPage = computed(() => pageNames[route.path] || 'Portfolio')
</script>

<template>
  <nav
    aria-label="Portfolio header"
    class="navbar min-h-16 border-b border-white/10 bg-[#050505] px-6 lg:px-8"
  >
    <div class="navbar-start">
      <NuxtLink to="/" class="flex items-center gap-3 text-white hover:text-yellow-400">
        <span class="font-black text-xl text-yellow-400">CB</span>
        <span class="font-semibold">Chester Besin</span>
      </NuxtLink>
    </div>

    <div class="navbar-end gap-3">
      <span class="hidden text-sm text-gray-500 sm:inline">{{ currentPage }}</span>
      <NuxtLink to="/" class="btn btn-ghost btn-sm text-gray-300 hover:text-yellow-400">
        Home
      </NuxtLink>
    </div>
  </nav>
</template>
