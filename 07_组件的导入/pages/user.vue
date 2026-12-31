<script setup lang="ts">
definePageMeta({
  layout: 'user',
})


function setLayout() {
  setPageLayout('default')
}

</script>

<template>
<div>我的页面</div>
  <Avatar/>
  <user-info></user-info>
  <button @click="setLayout">切换成默认布局</button>
</template>

<style scoped>

</style>