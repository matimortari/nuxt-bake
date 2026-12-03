<template>
  <div class="mx-auto flex w-full max-w-sm flex-col gap-4">
    <header class="flex flex-col gap-1 text-center">
      <h2>
        Sign In
      </h2>
      <p class="text-sm text-muted-foreground">
        Choose a provider to continue.
      </p>
    </header>

    <div class="flex flex-col gap-2">
      <p v-if="errorMessage" class="text-caption-danger rounded-md bg-danger/10 p-2" role="alert">
        {{ errorMessage }}
      </p>

      <button
        v-for="provider in OAUTH_PROVIDERS" :key="provider.name"
        type="button" class="btn w-full"
        @click="navigateTo(`/api/auth/${provider.name}`, { external: true })"
      >
        <icon :name="provider.icon" size="20" />
        <span>{{ provider.label }}</span>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
const { public: { baseURL } } = useRuntimeConfig()
const route = useRoute()

const OAUTH_PROVIDERS = [
  { name: "github", label: "Continue with GitHub", icon: "simple-icons:github" },
  { name: "google", label: "Continue with Google", icon: "simple-icons:google" },
]

const errorMessage = computed(() => {
  const error = route.query.error as string | undefined
  if (!error) {
    return null
  }

  const messages: Record<string, string> = {
    google_oauth_failed: "Google sign in failed. Please try again.",
    github_oauth_failed: "GitHub sign in failed. Please try again.",
    email_unverified: "Your email must be verified with the provider before signing in.",
    session_expired: "Your session has expired. Please sign in again.",
    session_timeout: "You were signed out due to inactivity.",
  }

  return messages[error] || "Authentication failed. Please try again."
})

definePageMeta({ middleware: "guest" })

useHead({
  title: "Sign In",
  link: [{ rel: "canonical", href: `${baseURL}/sign-in` }],
  meta: [{ name: "description", content: "Sign In page" }],
})
</script>
