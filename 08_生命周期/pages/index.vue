<template>
    <div>首页</div>
</template>

<script setup lang="ts">
if (import.meta.server) {
    console.log('这是服务端运行的代码111');
}
if (import.meta.client) {
    console.log('这是客户端运行的代码222');
}


</script>