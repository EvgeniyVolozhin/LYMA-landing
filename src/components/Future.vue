<script setup lang="ts">
import future from '../images/future/future.png' // поправь путь под свою структуру
</script>

<template>
  <section class="relative h-[520px] md:h-[640px] ">
    <img
      :src="future"
      alt="The future of wellness"
      class="absolute inset-0 h-full w-full object-cover"
    />

    <div class="absolute inset-0 bg-black/20" />

    <div class="relative z-10 mx-auto flex h-full max-w-[1200px] items-center justify-center px-4 text-center text-white">
      <div class="max-w-[760px]">
        <h1 class="text-[57px] leading-[1.1] font-light tracking-[0.02em] md:text-[64px]">
          THE FUTURE OF WELLNESS.
        </h1>

        <p class=" font-normal text-base mx-auto mt-6 max-w-[620px] text-[16px] tracking-[0.44px]  leading-[24.96px] text-white/90 md:text-[16px]">
          The perfect balance of science, nature and technology.
          <br class="hidden md:block" />
          Prepare to look and feel your absolute best.
        </p>

        <div class="mt-8 flex flex-wrap items-center justify-center gap-3 md:mt-10">
          <a
            href="#"
            class="inline-flex h-11 min-w-[170px] items-center justify-center border border-white/70 px-6 text-[11px] tracking-[0.22em] text-white hover:bg-white hover:text-black transition"
          >
            SUPPLEMENT
          </a>
          <a
            href="#"
            class="inline-flex h-11 min-w-[170px] items-center justify-center border border-white/70 px-6 text-[11px] tracking-[0.22em] text-white hover:bg-white hover:text-black transition"
          >
            LASER
          </a>
        </div>
      </div>
    </div>
  </section>
</template>