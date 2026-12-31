<script setup lang="ts">
/*
| 别名 | 指向 | 默认目录 |
|---|---|---|
| `@/`、`~/` | 应用源码目录 `srcDir` | `app/` |
| `@@/`、`~~/` | Nuxt 项目根目录 `rootDir` | `nuxt.config.ts` 所在的目录 |
*/
import MyAvatar from '@/components/avatar.vue'

const avatar1 = resolveComponent('avatar')
</script>

<template>
<div>我的关于</div>
  <component :is="MyAvatar"></component>
  <component :is="avatar1"></component>
</template>

<style scoped>

</style>