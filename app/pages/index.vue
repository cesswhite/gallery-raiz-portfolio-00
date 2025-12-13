<template>
    <NuxtLayout name="portfolio">
        <AppLayout class="py-24 px-4 lg:px-0">
            <div class="flex flex-col items-start">
                <div class="size-26  mb-4">
                    <HomePhoto :photo="photo" :alt="name" :width="100" :height="100" />
                </div>
                <HomeName :name="name" />
                <HomeBio :bio="bio" />
                <div class="mt-16 w-full">
                    <HomeGallery :gallery="gallery" />
                </div>
            </div>
        </AppLayout>
    </NuxtLayout>
</template>
<script setup lang="ts">
interface AppConfig {
    photo: string;
    name: string;
    bio: string;
    social_networks: any[];
    gallery: any[];
}
const appConfig = useAppConfig();
const { photo, name, bio, social_networks, gallery } = appConfig.data as AppConfig;

useSeoMeta({
    title: "Gallery: A Minimal portfolio template by Raíz designs",
    ogTitle: "Gallery: A Minimal portfolio template by Raíz designs",
    description: "A Minimal portfolio template by Raíz designs",
    ogDescription: "A Minimal portfolio template by Raíz designs",
    ogImage: "https://res.cloudinary.com/dpvsklksg/image/upload/ecov4/v420-og-image.webp",
    twitterCard: "summary_large_image",
    ogUrl: 'https://gallery.raizdecespedes.com/',
    twitterImage: "https://res.cloudinary.com/dpvsklksg/image/upload/ecov4/v420-og-image.webp",
    twitterTitle: "Gallery: A Minimal portfolio template by Raíz designs",
    twitterDescription: "A Minimal portfolio template by Raíz designs",
    ogImageWidth: 1200,
    ogImageHeight: 630,
});
</script>