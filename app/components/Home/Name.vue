<template>
    <h1 v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }" :enter="{ opacity: 1, filter: 'blur(0px)' }"
        :delay="200" :duration="1200" class="text-5xl font-bold text-dark-950 dark:text-dark-50 tracking-tighter">{{
            name
        }}</h1>
</template>

<script setup lang="ts">
const { name } = defineProps<{
    name: string;
}>();
</script>