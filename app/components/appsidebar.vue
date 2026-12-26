
<script setup>
import { House, UserRound, Code2, Award, FolderKanban } from '@lucide/vue'

const items = [
  { to: '/', label: 'Home', icon: House },
  { to: '/about', label: 'About Me', icon: UserRound },
  { to: '/stack', label: 'Tech Stack', icon: Code2 },
  { to: '/certificates', label: 'Certificates', icon: Award },
  { to: '/projects', label: 'Projects', icon: FolderKanban }
]

const route = useRoute()

// Correctly handle trailing slashes
const isActive = (to) => {
  const currentPath = route.path.replace(/\/+$/, '') || '/'
  return currentPath === to
}
</script>

<template>
  <nav
    aria-label="Main navigation"
    class="sidebar fixed bottom-0 left-0 w-full h-16
    lg:h-screen lg:w-20 lg:top-0 border-t lg:border-r
    lg:border-t-0 border-white/10 bg-[#050505]
    flex lg:flex-col items-center z-50
    transition-all duration-300 hover:lg:w-64"
  >
    <div class="hidden lg:block px-6 my-10 text-yellow-400 font-black text-3xl">
      CB
    </div>

    <div
      class="flex lg:flex-col justify-around lg:justify-start
      space-y-0 lg:space-y-4 w-full px-2"
    >
      <NuxtLink
        v-for="item in items"
        :key="item.to"
        :to="item.to"
        class="nav-btn flex items-center gap-4 p-3 rounded-xl w-full"
        :class="isActive(item.to)
          ? 'active text-yellow-400 bg-white/5'
          : 'text-gray-500 hover:text-yellow-400'"
        :aria-current="isActive(item.to) ? 'page' : undefined"
        :aria-label="item.label"
      >
        <component :is="item.icon" class="h-5 w-5 shrink-0" aria-hidden="true" />

        <span class="sidebar-text font-medium">
          {{ item.label }}
        </span>
      </NuxtLink>
    </div>
  </nav>
</template>
