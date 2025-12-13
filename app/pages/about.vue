<template>
    <NuxtLayout name="portfolio">
        <div class="w-full max-w-4xl mx-auto py-32 px-4 md:px-0 min-h-dvh">
            <AboutMe />
        </div>
    </NuxtLayout>
</template>

<script setup lang="ts">

useSeoMeta({
    title: "Gallery | About",
    ogTitle: "Gallery | About",
    description: "Gallery is a Open Source Template by Eco Development Studios",
    ogDescription: "Gallery is a Open Source Template by Eco Development Studios",
    ogImage: "https://d3ynb031qx3d1.cloudfront.net/general-demos/AfterlightImage.png",
    ogUrl: 'https://gallery.ecostudios.dev/about',
    twitterImage: "https://d3ynb031qx3d1.cloudfront.net/general-demos/AfterlightImage.png",
    twitterTitle: "Gallery | About",
    twitterDescription: "Gallery is a Open Source Template by Eco Development Studios",
    ogImageWidth: 1200,
    ogImageHeight: 630,
});
</script>