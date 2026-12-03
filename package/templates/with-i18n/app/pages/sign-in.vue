<template>
  <div class="mx-auto flex w-full max-w-sm flex-col gap-4">
    <header class="flex flex-col gap-1 text-center">
      <h2>
        {{ t("signIn.header") }}
      </h2>
      <p class="text-sm text-muted-foreground">
        {{ t("signIn.chooseProvider") }}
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
const { t } = useI18n()
const route = useRoute()

const OAUTH_PROVIDERS = [
  { name: "github", label: t("signIn.providers.github"), icon: "simple-icons:github" },
  { name: "google", label: t("signIn.providers.google"), icon: "simple-icons:google" },
]

const errorMessage = computed(() => {
  const error = route.query.error as string | undefined
  if (!error) {
    return null
  }

  const messages: Record<string, string> = {
    google_oauth_failed: t("signIn.messages.googleOAuthFailed"),
    github_oauth_failed: t("signIn.messages.githubOAuthFailed"),
    email_unverified: t("signIn.messages.emailUnverified"),
    session_expired: t("signIn.messages.sessionExpired"),
    session_timeout: t("signIn.messages.sessionTimeout"),
  }

  return messages[error] || t("signIn.messages.unknownError")
})

definePageMeta({ middleware: "guest" })

useHead({
  title: t("signIn.meta.title"),
  link: [{ rel: "canonical", href: `${baseURL}/sign-in` }],
  meta: [{ name: "description", content: t("signIn.meta.description") }],
})
</script>
