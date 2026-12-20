<script setup lang="ts">
withDefaults(defineProps<{
  images: string[]
  description: string
  price: string
  to: string
  tags?: string[]
  buttonLabel?: string
}>(), {
  tags: () => [],
  buttonLabel: 'Osta pilet'
})
</script>

<template>
  <UCard class="w-full max-w-sm overflow-hidden bg-[#182974] text-white ring-0"
    :ui="{ header: 'p-0 sm:p-0', body: 'p-4 sm:p-5', footer: 'p-4 sm:p-5 pt-0 sm:pt-0' }">
    <template #header>
      <UCarousel v-slot="{ item }" fade arrows dots :items="images" class="w-full" :ui="{ dots: 'bottom-3' }">
        <NuxtImg :src="item" alt="" class="h-auto w-full" loading="lazy" />
      </UCarousel>
    </template>

    <div v-if="tags.length" class="mb-3 flex flex-wrap gap-2">
      <UBadge v-for="tag in tags" :key="tag" :label="tag" variant="outline" size="sm"
        class="rounded-full bg-transparent text-[#ff6b35] ring-[#ff6b35]" />
    </div>

    <p class="text-sm leading-relaxed text-white/80">
      {{ description }}
    </p>

    <template #footer>
      <div class="flex items-center justify-between">
        <span class="text-lg font-bold">{{ price }}</span>
        <UButton label="Osta pilet" :to="to" />
      </div>
    </template>
  </UCard>
</template>