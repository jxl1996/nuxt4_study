<template>
    <div>用户页面</div>
    <div>ID: {{ $route.params.id }}</div>
    <div>查询参数：{{ $route.query }}</div>
</template>

<script setup lang="ts">
definePageMeta({
    validate: async (route) => {
        return /^\d+$/.test(route.params.id as string)
    }
})
</script>
