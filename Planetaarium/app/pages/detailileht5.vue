<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Kas oleme universumis üksi? Elu otsingud kosmoses</h1>

    <CarouselCard class="mx-auto max-w-3xl" :images="[
      '/maavalisel_planeedil.webp',
      '/05_04.webp',
      '/dna.webp'
    ]"
      description="Kas kusagil kaugete tähtede ümber võib leiduda veel elu? Võtame ette avastusretke väljapoole meie Päikesesüsteemi ning tutvume kaugete planeetide ja võimalike elukeskkondadega. Saame teada, kuidas teadlased otsivad maavälise elu jälgi ja millised saladused ootavad universumis veel avastamist."
      price="9€/13€" :tags="['Soovitatav vanus: 10+', '50 minutit']" to="/piletiost5" />

    <p class="text-center">
      Kas tekkis küsimus? Võta meiega ühendus!
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to=linnaplanetaarium@tallinn.ee" target="_blank"
        rel="noopener noreferrer" class="underline hover:text-[#ff6b35]">
        linnaplanetaarium@tallinn.ee
      </a> või meie <a href="/kontakt" class="underline hover:text-[#ff6b35]">kontaktlehe</a> kaudu.
    </p>

  </UContainer>
</template>