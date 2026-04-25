<script setup lang="ts">
import supplement from '../images/hero/hero1.png'
import laser from '../images/hero/hero2.png'

// Данные карточек, чтобы не дублировать разметку.
const cards = [
  {
    title: 'Supplement.',
    lines: ['Nine powerful ingredients.', 'One ultimate formula.'],
    image: supplement,
    alt: 'Supplement product',
  },
  {
    title: 'Laser.',
    lines: ['Ultimate skin regeneration.', 'A new dawn for beauty.'],
    image: laser,
    alt: 'Laser product',
  },
]
</script>

<template>
  <!--
    Вся секция:
    border-y + border-blue как в твоем рефе с тонкой синей линией.
  -->
  <section class="border-y-2 border-[#FFFFFF]">
    <!--
      Grid на 2 колонки с md, на мобиле 1 колонка.
      gap-0 чтобы карточки слипались как единый блок.
    -->
    <div class="grid grid-cols-1 gap-0 md:grid-cols-2">
      <!--
        Карточка:
        relative для абсолютного позиционирования текста поверх картинки.
        h-[360px]/md:h-[460px] — высота блока.
      -->
      <article
        v-for="card in cards"
        :key="card.title"
        class="relative h-[360px] overflow-hidden md:h-[460px] "
      >
        <!--
          Фон-картинка карточки.
          object-cover сохраняет пропорции и заполняет блок.
        -->
        <img
          :src="card.image"
          :alt="card.alt"
          class="absolute inset-0 h-full w-full object-cover"
          loading="lazy"
        />

        <!--
          Легкий темный оверлей, чтобы белый текст читался стабильнее.
        -->
        <div class="absolute inset-0 bg-black/20" />

        <!--
          Контент карточки:
          absolute inset-0 — на всю площадь.
          flex-col justify-end — прижимаем текст вниз (как в рефе).
          pb-8 md:pb-10 — отступ снизу.
          text-center text-white — центр + белый текст.
        -->
        <div class="absolute inset-0 z-10 flex flex-col items-center justify-end px-6 pb-8 text-center text-white md:pb-10">
          <!-- Заголовок -->
          <h3 class="text-[44px] leading-[1.05] font-light md:text-[56px]">
            {{ card.title }}
          </h3>

          <!-- Описание (2 строки) -->
          <p class="mt-3 text-[22px] leading-[1.35] text-white/90 md:text-[28px]">
            {{ card.lines[0] }}<br />
            {{ card.lines[1] }}
          </p>

          <!-- Низ карточки: ссылки действий -->
          <div class="mt-6 flex items-center gap-10 text-[11px] tracking-[0.2em]">
            <a href="#" class="uppercase transition hover:opacity-70">Discover</a>
            <a href="#" class="uppercase transition hover:opacity-70">Buy</a>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>