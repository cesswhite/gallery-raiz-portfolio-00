<template>
    <ClientOnly>
        <UButton aria-label="button to switch theme dark to light" @click="toggleDark" variant="link"
            class="cursor-pointer w-auto" color="neutral" size="xs" :icon="color.preference === 'dark'
                ? 'i-mdi-moon-full'
                : 'i-mdi-moon-new'
                " />
        <template #fallback>
            <USkeleton class="size-8" />
        </template>
    </ClientOnly>
</template>

<script setup>
const color = useColorMode();
function toggleDark() {
    color.preference = color.value === "dark" ? "light" : "dark";
}
</script>