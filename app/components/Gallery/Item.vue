<template>
    <div>
        <NuxtImg :src="image" :alt="alt" width="520" height="420" :placeholder="[100, 100, 100, 10]" format="webp"
            class="size-full object-cover min-h-56 max-h-56 rounded-3xl ring-1 ring-dark-950/10 dark:ring-dark-900 ring-offset-2 ring-offset-dark-50 dark:ring-offset-dark-950 shadow-dark-950/10 shadow-sm overflow-hidden" />
    </div>
</template>

<script setup lang="ts">
const { image, alt } = defineProps<{
    image: string;
    alt: string;
}>();
</script>