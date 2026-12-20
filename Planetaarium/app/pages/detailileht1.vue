<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Mustade aukude müsteerium: reis universumi sügavustesse</h1>

    <CarouselCard class="mx-auto max-w-3xl" :images="[
      '/solar_system.webp',
      '/maa.png',
      '/saturn.webp'
    ]"
      description="Mis peitub meie koduplaneedist kaugemal? Võta ette unustamatu kosmosereis läbi Päikesesüsteemi ning avasta maailmu, mis üllatavad ka kõige uudishimulikumaid rändureid! Meie teekond viib sind Merkuuri kuumadelt tasandikelt Neptuuni jäiste kaugusteni. Tee tutvust Marsi hiiglaslike vulkaanidega, imetle Saturni võimsaid rõngaid ning avasta, milliseid saladusi meie naaberplaneedid endas peidavad."
      price="7€/11€" :tags="['Soovitatav vanus: 6+', '45 minutit']" to="/piletiost1" />

    <p class="text-center">
      Kas tekkis küsimus? Võta meiega ühendus!
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to=linnaplanetaarium@tallinn.ee" target="_blank"
        rel="noopener noreferrer" class="underline hover:text-[#ff6b35]">
        linnaplanetaarium@tallinn.ee
      </a> või meie <a href="/kontakt" class="underline hover:text-[#ff6b35]">kontaktlehe</a> kaudu.
    </p>

  </UContainer>
</template>