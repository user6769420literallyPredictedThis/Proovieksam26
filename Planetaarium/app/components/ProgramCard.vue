<script setup lang="ts">
defineProps<{
  title: string
  description: string
  price: string
  to: string
  main: string
  top: string
  bottom: string
}>()
</script>

<template>
  <div class="grid overflow-hidden rounded-2xl bg-[#182974] text-white md:grid-cols-[55%_1fr]">
    <div class="grid h-56 grid-cols-[3fr_2fr] gap-px md:h-auto">
      <NuxtImg :src="main" alt="" class="h-full w-full object-cover" />
      <div class="grid min-h-0 grid-rows-2 gap-px">
        <NuxtImg :src="top" alt="" class="h-full w-full object-cover" />
        <NuxtImg :src="bottom" alt="" class="h-full w-full object-cover" />
      </div>
    </div>

    <div class="flex flex-col gap-4 p-6 md:p-10">
      <h3 class="text-xl font-bold md:text-3xl">{{ title }}</h3>
      <p class="text-sm leading-relaxed text-white/80">{{ description }}</p>
      <div class="mt-auto flex items-center justify-between pt-4">
        <span class="text-lg font-bold">{{ price }}</span>
        <UButton label="Loe lisaks" :to="to" />
      </div>
    </div>
  </div>
</template>