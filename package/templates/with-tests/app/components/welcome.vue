<template>
  <div class="flex flex-col gap-12">
    <header class="flex flex-col items-center gap-4 text-center">
      <img src="/favicon.svg" alt="Nuxt Bake" class="size-16">

      <div class="flex max-w-xl flex-col gap-4">
        <h1>
          Hello World!
        </h1>
        <p class="text-muted-foreground">
          You've successfully set up your Nuxt project via <code class="rounded-md bg-muted p-1 font-mono text-sm text-foreground">Nuxt Bake</code>. Start building from here.
        </p>
      </div>
    </header>

    <section class="flex flex-col gap-4">
      <h2 class="section-label">
        What's Included
      </h2>

      <ul class="grid grid-cols-2 gap-2 md:grid-cols-6 lg:grid-cols-7">
        <li v-for="feature in FEATURES" :key="feature.label" class="card flex flex-col items-start gap-2">
          <icon :name="feature.icon" :size="20" class="text-primary" />
          <span class="text-sm font-medium">{{ feature.label }}</span>
        </li>
      </ul>
    </section>
  </div>
</template>

<script setup lang="ts">
const FEATURES = [
  { icon: "simple-icons:nuxtdotjs", label: "Nuxt 4" },
  { icon: "simple-icons:typescript", label: "TypeScript 7" },
  { icon: "simple-icons:tailwindcss", label: "Tailwind CSS 4" },
  { icon: "simple-icons:iconify", label: "Nuxt Icons" },
  { icon: "ph:text-aa", label: "Google Fonts" },
  { icon: "icon-park-outline:pineapple", label: "Pinia" },
  { icon: "ph:lock-key-open", label: "OAuth" },
  { icon: "simple-icons:prisma", label: "Prisma" },
  { icon: "simple-icons:redis", label: "Redis" },
  { icon: "ph:magnifying-glass", label: "Nuxt SEO" },
  { icon: "simple-icons:playwright", label: "Playwright" },
  { icon: "simple-icons:vitest", label: "Vitest" },
  { icon: "simple-icons:eslint", label: "ESLint" },
]
</script>
