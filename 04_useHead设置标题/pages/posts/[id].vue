<template>
    <div>
        <h1>文章详情 {{ $route.params.id }}</h1>
    </div>
</template>

<script setup lang="ts">

const route = useRoute()
useHead({
    title: '文章详情 ' + route.params.id,
})
</script>