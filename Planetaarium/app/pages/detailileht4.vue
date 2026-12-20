<template>
  <UContainer class="mt-16 flex flex-col gap-10 md:mt-24 md:mb-24">
    <h1 class="text-center text-3xl font-bold md:text-4xl">Missioon Marss: kas sina jääksid ellu?</h1>

    <CarouselCard class="mx-auto max-w-3xl" :images="[
      '/mars_rover.png',
      '/astronaut.webp',
      '/greenhouse.webp'
    ]"
      description="Kas oled valmis astuma esimese sammu Punasele Planeedile? Avastame, milliste väljakutsetega tulevased astronaudid Marsil silmitsi seisavad. Kuidas leida vett, kasvatada toitu ja ehitada elupaik planeedile, kus tingimused erinevad täielikult Maa omadest? See põnev seiklus avab ukse kosmoseuuringute tulevikku!"
      price="8€/12€" :tags="['Soovitatav vanus: 8+', '45 minutit']" to="/piletiost4" />

    <p class="text-center">
      Kas tekkis küsimus? Võta meiega ühendus!
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to=linnaplanetaarium@tallinn.ee" target="_blank"
        rel="noopener noreferrer" class="underline hover:text-[#ff6b35]">
        linnaplanetaarium@tallinn.ee
      </a> või meie <a href="/kontakt" class="underline hover:text-[#ff6b35]">kontaktlehe</a> kaudu.
    </p>

  </UContainer>
</template>