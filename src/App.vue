<template>
  <div class="app-container">
    <router-view />
  </div>
</template>

<script lang="ts" setup>
// 应用根组件
</script>

<style lang="scss">
/* 全局背景图样式 */
.app-container {
  min-height: 100vh;
  width: 100%;
  background-image: url('@/assets/images/background.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-repeat: no-repeat;
  position: relative;
  overflow-x: hidden;
}

/* 为确保内容清晰可见，可以添加一个半透明的遮罩层 */
.app-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.1); /* 半透明黑色遮罩 - 降低透明度使页面更明亮 */
  z-index: 0;
}

/* 确保路由视图内容在遮罩层之上 */
.app-container > .router-view {
  position: relative;
  z-index: 1;
}
</style>
