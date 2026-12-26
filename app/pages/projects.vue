<script setup>
import { GitBranch, Paintbrush } from '@lucide/vue'

useSeoMeta({
  title: 'Projects | Chester Besin',
  description: 'Explore selected UI/UX and frontend projects by Chester Besin, including design work, tools, and project details.',
  ogTitle: 'Projects | Chester Besin',
  ogDescription: 'Selected UI/UX and frontend projects by Chester Besin.',
  ogImage: '/Images/photo1.jpg',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterImage: '/Images/photo1.jpg'
})

const asset = useAsset()

const { data: githubData } = useFetch('https://api.github.com/users/FujiChes', {
  key: 'github-profile',
  lazy: true,
  headers: {
    Accept: 'application/vnd.github+json'
  },
  transform: (profile) => ({
    publicRepos: profile.public_repos ?? 0,
    followers: profile.followers ?? 0,
    profileUrl: profile.html_url ?? 'https://github.com/FujiChes'
  })
})

const githubProfile = computed(() => ({
  publicRepos: githubData.value?.publicRepos ?? 3,
  followers: githubData.value?.followers ?? 4,
  profileUrl: githubData.value?.profileUrl ?? 'https://github.com/FujiChes'
}))

// To add a project: add one more object here.
//   image   -> picture shown on the card
//   preview -> larger picture shown when the card is clicked (falls back to `image`)
//   link    -> optional "View Project" button in the preview (leave '' for none)
const projects = [
  {
    id: 'student-handbook',
    image: '/Images/photo1.jpg',
    preview: '/Images/photo1.jpg',
    alt: 'Student Handbook Cover Design',
    icon: Paintbrush,
    tag: 'UI/UX Design',
    title: 'Student Handbook Cover Design',
    org: 'Charis Christian Institute · Design Suggestion',
    link: '',
    details: [
      { label: 'Type', value: 'Print & UI Design' },
      { label: 'Tools', value: 'Figma' },
      { label: 'Colors', value: 'Maroon & Bright Yellow' },
      { label: 'Focus', value: 'Typography & Layout' }
    ]
  }
]
const modal = reactive({ open: false, image: '', alt: '', title: '', link: '' })

function openModal(project) {
  modal.image = project.preview || project.image
  modal.alt = project.alt
  modal.title = project.title
  modal.link = project.link
  modal.open = true
}

useAnimateOnMount((anime) => {
  anime({ targets: '.proj-header', opacity: [0, 1], translateY: [40, 0], delay: anime.stagger(120), duration: 900, easing: 'easeOutExpo' })
  anime({ targets: '.proj-card', opacity: [0, 1], translateY: [60, 0], scale: [0.95, 1], delay: anime.stagger(150, { start: 400 }), duration: 900, easing: 'easeOutExpo' })
}, '.proj-header, .proj-card')
</script>

<template>
  <div>
    <section class="proj-section min-h-screen px-6 lg:px-20 py-20 pb-24 lg:pb-20 relative overflow-hidden">
      <div class="grid-bg"></div>
      <div class="yellow-glow"></div>

      <div class="relative z-10 w-full">
        <h2 class="proj-header text-yellow-400 uppercase tracking-[0.25em] text-sm font-bold mb-5">Work</h2>
        <h1 class="proj-header text-white text-4xl lg:text-6xl font-black font-heading mb-6 leading-tight">My Projects</h1>
        <p class="proj-header text-gray-400 text-lg max-w-2xl mb-16 leading-relaxed">
          A collection of projects I've designed and built. Click any card to view an enlarged preview.
        </p>

        <a
          v-if="githubProfile"
          :href="githubProfile.profileUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="proj-card mb-8 flex flex-wrap items-center justify-between gap-6 rounded-2xl border border-white/10 bg-white/[0.03] px-6 py-5"
        >
          <span class="flex items-center gap-4">
            <span class="flex h-12 w-12 items-center justify-center rounded-xl bg-yellow-400/10 text-yellow-400">
              <GitBranch class="h-6 w-6" aria-hidden="true" />
            </span>
            <span>
              <span class="block text-sm font-bold text-white">GitHub Integration</span>
              <span class="text-xs text-gray-500">Live public profile data</span>
            </span>
          </span>
          <span class="flex gap-6 text-sm">
            <span><strong class="text-yellow-400">{{ githubProfile.publicRepos }}</strong> repositories</span>
            <span><strong class="text-yellow-400">{{ githubProfile.followers }}</strong> followers</span>
          </span>
        </a>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          <div
            v-for="project in projects"
            :key="project.id"
            class="card proj-card bg-transparent shadow-none border border-white/5 rounded-3xl overflow-hidden cursor-pointer"
            @click="openModal(project)"
          >
            <div class="shine"></div>
            <div class="overflow-hidden bg-black flex items-center justify-center p-3">
              <img :src="project.image" :alt="project.alt" class="cert-image">
            </div>
            <div class="p-8 flex flex-col h-full">
              <div class="w-14 h-14 rounded-2xl bg-yellow-400/10 flex items-center justify-center mb-6">
                <component :is="project.icon" class="h-6 w-6 text-yellow-400" aria-hidden="true" />
              </div>
              <span class="mb-5 text-[10px] uppercase tracking-[0.25em] text-yellow-400 border border-yellow-400/30 bg-yellow-400/10 px-3 py-1 rounded-full font-bold w-fit">{{ project.tag }}</span>
              <h3 class="text-white text-2xl font-bold mb-2">{{ project.title }}</h3>
              <p class="text-gray-500 text-sm mb-8">{{ project.org }}</p>
              <div class="border-t border-white/5 pt-5 space-y-3 text-sm">
                <div v-for="d in project.details" :key="d.label" class="flex justify-between">
                  <span class="text-gray-500">{{ d.label }}</span>
                  <span class="text-white">{{ d.value }}</span>
                </div>
              </div>
              <button
                type="button"
                class="mt-6 self-start text-sm font-semibold text-yellow-400 underline underline-offset-4 hover:text-yellow-300 focus-visible:outline focus-visible:outline-2 focus-visible:outline-yellow-400 focus-visible:outline-offset-2"
                @click.stop="openModal(project)"
              >
                Preview project
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <ImageModal
      :open="modal.open"
      :image="modal.image"
      :alt="modal.alt"
      :title="modal.title"
      :link="modal.link"
      subtitle="Project preview."
      link-label="View Project"
      @close="modal.open = false"
    />
  </div>
</template>