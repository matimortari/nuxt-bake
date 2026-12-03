<template>
  <div class="flex flex-col gap-12">
    <header class="flex flex-col items-center gap-4 text-center">
      <img src="/favicon.svg" alt="Nuxt Bake" class="size-16">

      <div class="flex max-w-xl flex-col gap-4">
        <h1>
          {{ t("index.header.title") }}
        </h1>
        <p class="text-muted-foreground">
          {{ t("index.header.description") }}
        </p>
      </div>
    </header>

    <section class="flex flex-col gap-4">
      <h2 class="section-label">
        {{ t("index.features") }}
      </h2>

      <ul class="grid grid-cols-2 gap-2 md:grid-cols-7">
        <li v-for="feature in FEATURES" :key="feature.key" class="card flex flex-col items-start gap-2">
          <icon :name="feature.icon" :size="20" class="text-primary" />
          <span class="text-sm font-medium">{{ t(`index.featureList.${feature.key}`) }}</span>
        </li>
      </ul>
    </section>
  </div>
</template>

<script setup lang="ts">
const { t } = useI18n()

const FEATURES = [
  { icon: "simple-icons:nuxtdotjs", key: "nuxt" },
  { icon: "simple-icons:typescript", key: "typescript" },
  { icon: "simple-icons:tailwindcss", key: "tailwind" },
  { icon: "simple-icons:iconify", key: "icons" },
  { icon: "ph:text-aa", key: "fonts" },
  { icon: "icon-park-outline:pineapple", key: "pinia" },
  { icon: "ph:lock-key-open", key: "oauth" },
  { icon: "simple-icons:prisma", key: "prisma" },
  { icon: "simple-icons:redis", key: "redis" },
  { icon: "ph:magnifying-glass", key: "seo" },
  { icon: "simple-icons:playwright", key: "playwright" },
  { icon: "simple-icons:vitest", key: "vitest" },
  { icon: "simple-icons:eslint", key: "eslint" },
  { icon: "ph:translate", key: "i18n" },
]
</script>
