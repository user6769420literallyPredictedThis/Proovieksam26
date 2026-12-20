<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Tähtedesse kirjutatud: legendid öötaevas</h1>

    <CarouselCard class="mx-auto max-w-3xl" :images="[
      '/big_dipper.png',
      '/stargazing_telescope.webp',
      '/taevakaart_ja_teleskoop.webp'
    ]"
      description="Kas oled kunagi mõelnud, milliseid lugusid jutustavad tähed? Rändame läbi tähistaeva, kohtume müütiliste kangelastega ja õpime tundma tuntumaid tähtkujusid. Kaunid taevavaated ja põnevad legendid muudavad selle elamuse meeldejäävaks nii väikestele kui ka suurtele unistajatele."
      price="6€/9€" :tags="['Soovitatav vanus: 5+', '35 minutit']" to="/piletiost3" />

    <p class="text-center">
      Kas tekkis küsimus? Võta meiega ühendus!
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to=linnaplanetaarium@tallinn.ee" target="_blank"
        rel="noopener noreferrer" class="underline hover:text-[#ff6b35]">
        linnaplanetaarium@tallinn.ee
      </a> või meie <a href="/kontakt" class="underline hover:text-[#ff6b35]">kontaktlehe</a> kaudu.
    </p>

  </UContainer>
</template>