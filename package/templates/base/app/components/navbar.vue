<template>
  <header class="sticky top-0 z-40 border-b bg-background/80 backdrop-blur-md">
    <nav class="mx-auto flex h-14 w-full max-w-5xl items-center justify-between px-4">
      <div class="navigation-group gap-4">
        <nuxt-link to="/" class="flex items-center" aria-label="Nuxt Bake home">
          <img src="/favicon.svg" alt="Nuxt Bake" class="size-7">
        </nuxt-link>
      </div>

      <div class="navigation-group">
        <template v-if="loggedIn">
          <span class="hidden text-sm text-muted-foreground sm:inline">
            {{ user?.name }}
          </span>
          <button type="button" class="btn" @click="signOut">
            Logout
          </button>
        </template>
        <nuxt-link v-else to="/sign-in" class="btn-primary">
          Sign In
        </nuxt-link>

        <nuxt-link to="https://github.com/matimortari/nuxt-bake" class="btn-ghost" aria-label="GitHub">
          <icon name="simple-icons:github" size="20" />
        </nuxt-link>

        <button type="button" class="btn-ghost" aria-label="Toggle theme" @click="toggleTheme">
          <icon :name="themeIcon" size="20" />
        </button>
      </div>
    </nav>
  </header>
</template>

<script setup lang="ts">
const { toggleTheme, themeIcon } = useTheme()
const { loggedIn, user } = useUserSession()
const { signOut } = useSession()
</script>
