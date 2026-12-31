<script setup lang="ts">
const showComment = ref(false)
</script>

<template>
  <div>
    <div>我是首页</div>
    <button @click="showComment=true">查看评论</button>
    <!-- 懒加载组件需要有条件判断 -->
    <lazy-posts-comment v-if="showComment"></lazy-posts-comment>

    <client-only>
      <div>11122</div>
      <template #fallback>
        <div>地图加载中....</div>
      </template>
    </client-only>
  </div>


</template>

<style scoped>

</style>