<script setup lang="ts">
import type { ButtonProps } from '@nuxt/ui'
import type { TableColumn, TableRow } from '@nuxt/ui'

const links = ref<ButtonProps[]>([
  {
    label: 'Programmid',
    to: '/programmid',
  },
])

const programmid = [
  { id: 1, "programmi nimi": 'Teekond tundmatusse: Päikesesüsteemi saladused', "kuupäev": '12.12', "kellaeg": '14.00' },
  { id: 2, "programmi nimi": 'Mustade aukude müsteerium: reis universumi sügavustesse', "kuupäev": '13.12', "kellaeg": '15.30' },
  { id: 3, "programmi nimi": 'Avasta universumi imesid!', "kuupäev": '15.12', "kellaeg": '16.30' }
]

const columnVisibility = ref({
  id: false
})
</script>

<template>
  <UPageHero title="Avasta universumi imesid!"
    description="Meie planetaarium viib teid põnevale seiklusele läbi tähtede ja planeetide. Tule ja avasta kosmose imelisi saladusi koos meiega!"
    :links="links" class="relative isolate overflow-hidden" :ui="{ title: 'text-white', description: 'text-white/80' }">
    <template #top>
      <NuxtImg src="/hero.webp" alt="" class="absolute inset-0 -z-10 h-full w-full object-cover" />
      <div class="absolute inset-0 -z-10 bg-black/50" aria-hidden="true" />
    </template>
  </UPageHero>

  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">

    <h1 class="text-center text-3xl font-bold md:text-4xl">Uued programmid</h1>

    <template>
      <div class="flex flex-col overflow-hidden rounded-2xl bg-[#182974] text-white md:flex-row">
        <NuxtImg src="/solar_system.webp" alt="Päikesesüsteem"
          class="h-48 w-full shrink-0 object-cover md:h-auto md:w-2/5" />
        <div class="flex w-full flex-1 flex-col items-start justify-center gap-4 p-6 md:p-10">
          <h3 class="text-xl font-bold">Teekond tundmatusse: Päikesesüsteemi saladused</h3>
          <p class="text-sm text-white/80">Mis peitub meie koduplaneedist kaugemal? Võta ette unustamatu kosmosereis
            läbi Päikesesüsteemi ning avasta maailmu, mis üllatavad ka kõige uudishimulikumaid rändureid! Meie teekond
            viib sind Merkuuri kuumadelt tasandikelt Neptuuni jäiste kaugusteni. Tee tutvust Marsi hiiglaslike
            vulkaanidega, imetle Saturni võimsaid rõngaid ning avasta, milliseid saladusi meie naaberplaneedid endas
            peidavad.</p>
          <UButton label="Loe lisaks" to="/programmid" />
        </div>
      </div>
    </template>

    <template>
      <div class="flex flex-col overflow-hidden rounded-2xl bg-[#182974] text-white md:flex-row">
        <NuxtImg src="/spacetime_curvature.webp" alt="Aegruumi kõverus"
          class="h-48 w-full shrink-0 object-cover md:h-auto md:w-2/5" />
        <div class="flex w-full flex-1 flex-col items-start justify-center gap-4 p-6 md:p-10">
          <h3 class="text-xl font-bold">Mustade aukude müsteerium: reis universumi sügavustesse</h3>
          <p class="text-sm text-white/80">Mis juhtub paigas, kus gravitatsioon on nii tugev, et isegi valgus ei pääse
            põgenema? Avastame koos mustade aukude salapärase maailma ning uurime, kuidas need tekivad ja miks nad
            teadlastele nii suurt huvi pakuvad.</p>
          <UButton label="Loe lisaks" to="/programmid" />
        </div>
      </div>
    </template>

    <h1 class="text-center text-3xl font-bold md:text-4xl">Ajakava</h1>

    <UTable v-model:column-visibility="columnVisibility" :data="programmid">
      <template #name-cell="{ row }">
        <span>{{ row.original["programmi nimi"] }}</span>
      </template>
      <template #date-cell="{ row }">
        <span>{{ row.original["kuupäev"] }}</span>
      </template>
      <template #time-cell="{ row }">
        <span>{{ row.original["kellaeg"] }}</span>
      </template>
    </UTable>

  </UContainer>
</template>