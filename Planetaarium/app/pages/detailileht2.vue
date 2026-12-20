<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Mustade aukude müsteerium: reis universumi sügavustesse</h1>

    <CarouselCard class="mx-auto max-w-3xl" :images="[
      '/spacetime_curvature.webp',
      '/black-hole.png',
      '/02_04.webp'
    ]"
      description="Mis juhtub paigas, kus gravitatsioon on nii tugev, et isegi valgus ei pääse põgenema? Avastame koos mustade aukude salapärase maailma ning uurime, kuidas need tekivad ja miks nad teadlastele nii suurt huvi pakuvad."
      price="9€/13€" :tags="['Soovitatav vanus: 10+', '50 minutit']" to="/piletiost2" />

    <p class="text-center">
      Kas tekkis küsimus? Võta meiega ühendus!
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to=linnaplanetaarium@tallinn.ee" target="_blank"
        rel="noopener noreferrer" class="underline hover:text-[#ff6b35]">
        linnaplanetaarium@tallinn.ee
      </a> või meie <a href="/kontakt" class="underline hover:text-[#ff6b35]">kontaktlehe</a> kaudu.
    </p>

  </UContainer>
</template>