<template>
    <NuxtImg v-if="photo" v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }"
        :enter="{ opacity: 1, filter: 'blur(0px)' }" :delay="100" :duration="1200" :src="photo" :alt="alt" width="100"
        height="100" :placeholder="[100, 100, 100, 10]"
        class="size-full object-cover  object-center rounded-3xl ring-1 ring-dark-950/10 dark:ring-dark-900 ring-offset-2 ring-offset-dark-50 dark:ring-offset-dark-950 shadow-dark-950/10 shadow-sm overflow-hidden" />
</template>

<script setup lang="ts">
const { photo, alt } = defineProps<{
    photo: string;
    alt: string;
}>();
</script>