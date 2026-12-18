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