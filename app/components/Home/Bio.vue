<template>
    <p v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }" :enter="{ opacity: 1, filter: 'blur(0px)' }"
        :delay="300" :duration="1200" class="text-lg font-normal text-dark-950/60 dark:text-dark-50/70">{{ bio }}</p>
</template>

<script setup lang="ts">
const { bio } = defineProps<{
    bio: string;
}>();
</script>