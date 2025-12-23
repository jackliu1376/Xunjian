<script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <HelloWorld msg="智慧林业巡检管理系统" :taskId="1001" />
</template>

<style>
/* 清除默认的居中样式，让布局更符合移动端App的感觉 */
#app {
  max-width: 1280px;
  margin: 0 auto;
  padding: 2rem;
  text-align: center;
}

body {
  margin: 0;
  background-color: #f5f5f5; /* 给背景一个浅灰色，突出上报表单 [cite: 2] */
}
</style>