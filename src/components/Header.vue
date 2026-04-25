<script setup lang="ts">
const leftNav = ['SUPPLEMENT', 'LASER', 'REVIEWS', 'JOURNAL', 'ABOUT']
const rightNav = ['HELP & SUPPORT', 'ACTIVATE', 'ACCOUNT']
</script>

<template>
  <header class="sticky top-0 z-50 border-t-5 border-[#FFFFFF] bg-white">
    <div
      class="mx-auto grid h-14 max-w-[1340px] grid-cols-[1fr_auto_1fr] items-center px-4 text-[10px] tracking-[0.16em] text-[#8b9098] md:px-6"
    >
      <nav class="hidden items-center gap-5 md:flex">
        <a
          v-for="item in leftNav"
          :key="item"
          href="#"
          class="transition-colors hover:text-[#1f2430]"
        >
          {{ item }}
        </a>
      </nav>

      <a
        href="#"
        class="justify-self-center text-[16px] tracking-[0.55em] text-[#111827]"
      >
        <img src="./../images/logo.png" alt="">
      </a>

      <div class="ml-auto flex items-center gap-5">
        <nav class="hidden items-center gap-5 md:flex">
          <a
            v-for="item in rightNav"
            :key="item"
            href="#"
            class="transition-colors hover:text-[#1f2430]"
          >
            {{ item }}
          </a>
        </nav>

        <a
          href="#"
          class="inline-flex h-6 min-w-14 items-center justify-center bg-black px-3 text-[9px] tracking-[0.2em] text-white"
        >
          BUY
        </a>
      </div>
    </div>
  </header>
</template>