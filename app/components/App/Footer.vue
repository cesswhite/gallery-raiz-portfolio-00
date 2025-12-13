<template>
    <footer
        class="bg-white dark:bg-black relative flex h-auto w-full justify-center items-center flex-col gap-4 overflow-hidden px-4 py-4">
        <DataSocial :social_networks="social_networks" />
        <div class="text-dark-950/60 dark:text-dark-50/60 text-center text-xs">
            ©Gallery is a Open Source Template by Eco Development Studios
        </div>
    </footer>
</template>

<script setup lang="ts">
interface AppConfig {
    social_networks: any[];
}
const appConfig = useAppConfig();
const { social_networks } = appConfig.data as AppConfig;
</script>