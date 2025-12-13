<template>
    <div class="flex flex-col items-start">
        <h1 v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }" :enter="{ opacity: 1, filter: 'blur(0px)' }"
            :delay="200" :duration="1200" class="text-5xl font-bold text-dark-950 dark:text-dark-50 tracking-tighter">
            About Me
        </h1>
        <p v-motion :initial="{ opacity: 0, filter: 'blur(10px)' }" :enter="{ opacity: 1, filter: 'blur(0px)' }"
            :delay="200" :duration="1200" class="text-lg font-normal text-dark-950/60 dark:text-dark-50/70 mt-4">
            I’m a software engineer with a deep enthusiasm for crafting meaningful digital experiences. My skills range
            from frontend frameworks to backend development, and I thrive on working with modern, efficient technologies
            to build scalable and maintainable applications. I enjoy problem solving and am motivated by collaborating
            with others to turn creative ideas into intuitive, impactful products.<br /><br />
            I believe in continuous learning and the value of staying curious—whether I’m exploring emerging tools,
            optimizing performance, or refining user interfaces. My passion lies in creating web applications that blend
            elegant design with robust functionality, always striving to make a difference through thoughtful
            engineering.<br /><br />
            Beyond the code, I’m driven by a desire to improve, adapt, and grow. I welcome new challenges and am always
            eager to contribute my skills and energy to make every project a success.
        </p>
    </div>
</template>

<script setup lang="ts">

</script>