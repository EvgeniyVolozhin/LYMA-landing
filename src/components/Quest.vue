<script setup="ts">
    import quest from '../images/quest/quest.png'
</script>

<template>
    <section class="relative items-center justify-center flex bg-black h-[520px] md:h-[640px]">
        <img :src="quest" alt="quest" class="max-w-full max-h-full object-contain">
        <div class="absolute">
            <h1 class="text-white">Wellness innovation at its <span>scientific best.</span></h1>
        </div>
    </section>
</template>