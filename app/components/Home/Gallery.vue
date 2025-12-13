<template>
    <div class="grid grid-cols-12 gap-4">
        <template v-for="(image, index) in gallery" :key="image.url">
            <div
                class="relative cursor-pointer col-span-full sm:col-span-6 md:col-span-4 lg:col-span-3 2xl:col-span-2 grayscale hover:grayscale-0 hover:saturate-150 hover:shadow-lg transition-all duration-300 ease-in-out">
                <div v-if="!loaded[index]" class="absolute inset-0 z-10">
                    <USkeleton class="w-full h-56 rounded-3xl" />
                </div>
                <NuxtImg :src="image.url" :alt="image.alt" width="520" height="420" :placeholder="[100, 100, 80, 20]"
                    format="webp" v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }"
                    :enter="{ opacity: 1, filter: 'blur(0px)' }" :delay="index * 100"
                    class="size-full object-cover min-h-56 max-h-56 rounded-3xl ring-1 ring-dark-950/10 dark:ring-dark-900 ring-offset-2 ring-offset-dark-50 dark:ring-offset-dark-950 shadow-dark-950/10 shadow-sm overflow-hidden"
                    @load="loaded[index] = true" @error="loaded[index] = true" />
            </div>
        </template>
    </div>
</template>

<script setup lang="ts">
const { gallery } = defineProps<{
    gallery: any[];
}>();

const loaded = ref<boolean[]>(new Array(gallery.length).fill(false));
</script>