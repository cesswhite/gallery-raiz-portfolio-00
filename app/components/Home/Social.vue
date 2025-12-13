<template>
    <div v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }" :enter="{ opacity: 1, filter: 'blur(0px)' }"
        :delay="400" :duration="1200" class="flex flex-row gap-x-2">
        <UButton v-for="social_network in social_networks" :to="social_network.url" :target="social_network.target"
            variant="link" color="neutral" size="xs" class="underline p-0">
            {{ social_network.name }}
        </UButton>
    </div>
</template>

<script setup lang="ts">
const { social_networks } = defineProps<{
    social_networks: any[];
}>();
</script>