<script setup lang="ts">
import type { FormError, FormSubmitEvent } from '@nuxt/ui'

const ADULT_PRICE = 11
const CHILD_PRICE = 7

const state = reactive({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  adults: 0,
  children: 0
})

type State = typeof state

const total = computed(() => state.adults * ADULT_PRICE + state.children * CHILD_PRICE)
const totalLabel = computed(() => `${total.value.toFixed(2)}€`)

const toast = useToast()
const loading = ref(false)

const fieldUi = {
  base: 'rounded-xl bg-transparent text-white placeholder:text-white/70 ring-[#ff6b35]/80 focus-visible:ring-2 focus-visible:ring-[#ff6b35]'
}

const numberUi = {
  base: 'rounded-xl bg-transparent text-center text-white ring-[#ff6b35]/80',
  increment: 'text-[#ff6b35]',
  decrement: 'text-[#ff6b35]'
}

function validate(s: Partial<State>): FormError[] {
  const errors: FormError[] = []
  if (!s.firstName) errors.push({ name: 'firstName', message: 'Sisesta eesnimi' })
  if (!s.lastName) errors.push({ name: 'lastName', message: 'Sisesta perekonnanimi' })
  if (!s.email || !/^\S+@\S+\.\S+$/.test(s.email)) {
    errors.push({ name: 'email', message: 'Sisesta korrektne e-posti aadress' })
  }
  if (!s.adults && !s.children) {
    errors.push({ name: 'adults', message: 'Vali vähemalt üks pilet' })
  }
  return errors
}

async function onSubmit(event: FormSubmitEvent<State>) {
  loading.value = true
  try {
    toast.add({ title: 'Tellimus vastu võetud', color: 'success' })
  } catch {
    toast.add({ title: 'Viga', description: 'Proovi uuesti.', color: 'error' })
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Seansile pileti ost</h1>

    <div class="mx-auto w-full max-w-5xl px-4 py-10">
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
          </div>
        </div>
      </template>

      <div class="mt-6 rounded-3xl bg-[#182974] p-6 text-white md:p-10">
        <div class="mx-auto w-full max-w-md">
          <h2 class="text-3xl font-extrabold">Kontakt info</h2>

          <UForm :state="state" :validate="validate" class="mt-6 flex flex-col gap-5" @submit="onSubmit">
            <div class="grid gap-5 sm:grid-cols-2">
              <UFormField name="firstName">
                <UInput v-model="state.firstName" placeholder="Eesnimi" size="lg" class="w-full" :ui="fieldUi" />
              </UFormField>
              <UFormField name="lastName">
                <UInput v-model="state.lastName" placeholder="Perekonnanimi" size="lg" class="w-full" :ui="fieldUi" />
              </UFormField>
            </div>

            <UFormField name="email">
              <UInput v-model="state.email" type="email" placeholder="Email" size="lg" class="w-full" :ui="fieldUi" />
            </UFormField>

            <UFormField name="phone">
              <UInput v-model="state.phone" type="tel" placeholder="Telefon" size="lg" class="w-full" :ui="fieldUi" />
            </UFormField>

            <UFormField name="adults">
              <div class="flex items-center justify-between gap-4">
                <span class="text-sm">Täiskasvanute pilet</span>
                <UInputNumber v-model="state.adults" :min="0" :max="20" class="w-32" :ui="numberUi" />
              </div>
            </UFormField>

            <div class="flex items-center justify-between gap-4">
              <span class="text-sm">Laste pilet (&gt;12a)</span>
              <UInputNumber v-model="state.children" :min="0" :max="20" class="w-32" :ui="numberUi" />
            </div>

            <div class="mt-6 flex items-center justify-between">
              <span class="text-xl font-bold">{{ totalLabel }}</span>
              <UButton type="submit" label="Jätka maksmisele" :loading="loading" :disabled="total === 0"
                class="bg-[#ff6b35] text-[#182974] hover:bg-[#e5501a]" />
            </div>
          </UForm>
        </div>
      </div>
    </div>
  </UContainer>
</template>