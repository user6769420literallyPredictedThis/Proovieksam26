<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Teekond tundmatusse: Päikesesüsteemi saladused</h1>

    <CarouselCard class="mx-auto max-w-3xl" :images="[
      '/solar_system.webp',
      '/maa.png',
      '/saturn.webp'
    ]"
      description="Mis peitub meie koduplaneedist kaugemal? Võta ette unustamatu kosmosereis läbi Päikesesüsteemi ning avasta maailmu, mis üllatavad ka kõige uudishimulikumaid rändureid! Meie teekond viib sind Merkuuri kuumadelt tasandikelt Neptuuni jäiste kaugusteni. Tee tutvust Marsi hiiglaslike vulkaanidega, imetle Saturni võimsaid rõngaid ning avasta, milliseid saladusi meie naaberplaneedid endas peidavad."
      price="7€/11€" :tags="['Soovitatav vanus: 6+', '45 minutit']" to="/piletiost1"
      />

  </UContainer>
</template>