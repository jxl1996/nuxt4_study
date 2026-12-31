<template>
  <div>
    <nuxt-page></nuxt-page>
  </div>
</template>


<script setup lang="ts">
useHead({
    title: 'Mynuxt',
})

useSeoMeta({
  title: '我的标题',
  ogTitle:"社交媒体的标题",
  description:"网站的详细描述",
  ogDescription:"这是在社交媒体的详细描述",
})
</script>
