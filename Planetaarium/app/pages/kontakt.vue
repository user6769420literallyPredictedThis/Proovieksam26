<script setup lang="ts">
import type { FormError, FormSubmitEvent } from '@nuxt/ui'

const state = reactive({
    firstName: '',
    lastName: '',
    email: '',
    phone: '',
    message: ''
})

type State = typeof state

const toast = useToast()
const loading = ref(false)

// Shared styling for every input: transparent, orange outline, white text
const fieldUi = {
    base: 'rounded-xl bg-transparent text-white placeholder:text-white/70 ring-[#ff6b35]/80 focus-visible:ring-2 focus-visible:ring-[#ff6b35]'
}

function validate(s: Partial<State>): FormError[] {
    const errors: FormError[] = []
    if (!s.firstName) errors.push({ name: 'firstName', message: 'Sisesta eesnimi' })
    if (!s.lastName) errors.push({ name: 'lastName', message: 'Sisesta perekonnanimi' })
    if (!s.email || !/^\S+@\S+\.\S+$/.test(s.email)) {
        errors.push({ name: 'email', message: 'Sisesta korrektne e-posti aadress' })
    }
    if (!s.message) errors.push({ name: 'message', message: 'Kirjuta sõnum' })
    return errors
}

async function onSubmit(event: FormSubmitEvent<State>) {
    loading.value = true
    try {
        // TODO: send event.data to your backend, e.g.
        // await $fetch('/api/contact', { method: 'POST', body: event.data })
        toast.add({ title: 'Aitäh!', description: 'Sõnum on saadetud.', color: 'success' })
        Object.assign(state, { firstName: '', lastName: '', email: '', phone: '', message: '' })
    } catch {
        toast.add({ title: 'Viga', description: 'Sõnumi saatmine ebaõnnestus.', color: 'error' })
    } finally {
        loading.value = false
    }
}
</script>

<template>
    <div class="mx-auto my-10 w-full max-w-xl rounded-3xl bg-[#182974] p-8 text-white">
        <h1 class="text-4xl font-extrabold">Võta meiega ühendust!</h1>

        <UForm :state="state" :validate="validate" class="mt-8 flex flex-col gap-5 px-6" @submit="onSubmit">
            <div class="grid gap-5 sm:grid-cols-2">
                <UFormField name="firstName">
                    <UInput v-model="state.firstName" placeholder="Eesnimi" size="lg" class="w-full" :ui="fieldUi" />
                </UFormField>
                <UFormField name="lastName">
                    <UInput v-model="state.lastName" placeholder="Perekonnanimi" size="lg" class="w-full"
                        :ui="fieldUi" />
                </UFormField>
            </div>

            <UFormField name="email">
                <UInput v-model="state.email" type="email" placeholder="Email" size="lg" class="w-full" :ui="fieldUi" />
            </UFormField>

            <UFormField name="phone">
                <UInput v-model="state.phone" type="tel" placeholder="Telefon" size="lg" class="w-full" :ui="fieldUi" />
            </UFormField>

            <UFormField name="message">
                <UTextarea v-model="state.message" placeholder="Teie sõnum meile" :rows="7" size="lg" class="w-full"
                    :ui="fieldUi" />
            </UFormField>

            <div class="flex justify-end pt-2">
                <UButton type="submit" label="Saada" :loading="loading"
                    class="bg-[#ff6b35] text-[#182974] hover:bg-[#e5501a]" />
            </div>
        </UForm>
    </div>
</template>