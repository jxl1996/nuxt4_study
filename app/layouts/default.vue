<script setup lang="ts">

</script>

<template>
<div class="my-blog-layout">
  <header>
    <nav>
      <nuxt-link to="/">首页</nuxt-link>
      <nuxt-link to="/about">关于</nuxt-link>
      <nuxt-link to="/user">我的</nuxt-link>
    </nav>
  </header>

  <main>
    <slot></slot>
  </main>

  <footer>
    我是底部
  </footer>
</div>
</template>

<style scoped>
header {
  border-bottom: 1px solid #eee ;
  padding: 1rem;
}

footer {
  margin-top: 2rem;
  text-align: center;
  color: #999;
}
</style>