<template>
    <header class="w-full fixed top-0 left-0 z-50 py-4 ">
        <AppLayout class="px-4 lg:px-0">
            <div
                class="w-full mx-auto flex items-center justify-between h-10 rounded-3xl ring-1 ring-dark-950/10 dark:ring-dark-900 ring-offset-2 ring-offset-dark-50 dark:ring-offset-dark-950 shadow-dark-950/10 shadow-sm overflow-hidden px-4 bg-white/90 dark:bg-black/90 backdrop-blur-sm">
                <nav class="flex flex-col items-center justify-center gap-4 md:flex-row ">
                    <template v-for="(nav, index) in other_navigation" :key="index">
                        <ULink :to="nav.link" color="neutral" class="p-0 text-sm"
                            active-class="font-medium text-dark-900 dark:text-dark-50" inactive-class="text-muted">
                            {{ nav.label }}
                        </ULink>
                    </template>
                </nav>
                <div class="inline-block">
                    <AppSwitchMode />
                </div>
            </div>
        </AppLayout>
    </header>
</template>

<script setup lang="ts">
const other_navigation = [
    {
        label: "Home",
        link: "/",
    },
    {
        label: "About",
        link: "/about",
    },
    {
        label: "Gallery",
        link: "/gallery",
    },
    {
        label: "Contact",
        link: "/contact",
    },
];

</script>