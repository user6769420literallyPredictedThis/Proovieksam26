<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const route = useRoute()

const items = computed<NavigationMenuItem[]>(() => [
  {
    label: 'Programmid',
    to: '/programmid',
    active: route.path.startsWith('/programmid')
  },
  {
    label: 'Kontakt',
    to: '/kontakt',
    active: route.path.startsWith('/kontakt')
  },
]);
</script>
<template>
  <UApp>
    <UHeader mode="slideover" :menu="{ side: 'right', ui: { content: 'max-w-xs' } }">
      <template #title>
        <img src="/logo-light.svg" alt="Planetaarium" class="h-6 w-auto dark:hidden" />
        <img src="/logo-dark.svg" alt="Planetaarium" class="h-6 w-auto hidden dark:block" />
      </template>

      <UNavigationMenu :items="items" />

      <template #right>
        <UColorModeButton />
      </template>

      <template #body>
        <UNavigationMenu :items="items" orientation="vertical" class="-mx-2.5" />
      </template>
    </UHeader>

    <NuxtRouteAnnouncer />
    <NuxtPage />

    <UFooter>

      <template #bottom>
        <div class="flex justify-center">
          <img src="/logo-light.svg" alt="Planetaarium" class="h-8 w-auto dark:hidden" />
          <img src="/logo-dark.svg" alt="Planetaarium" class="h-8 w-auto hidden dark:block" />
        </div>
      </template>

      <template #left>
        <p class="text-muted text-sm">Copyright © {{ new Date().getFullYear() }}</p>
      </template>

      <UNavigationMenu :items="items" variant="link" />

      <template #right>
        <UButton icon="i-simple-icons-github" color="neutral" variant="ghost"
          to="https://github.com/user6769420literallyPredictedThis/Proovieksam26" target="_blank" aria-label="GitHub" />
      </template>
    </UFooter>
  </UApp>
</template>
