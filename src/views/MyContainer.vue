<template>
  <el-container>
    <el-header>
      <my-header></my-header>
    </el-header>
    <el-main>
      <router-view />
      <my-current-play></my-current-play>
      <my-play-bar></my-play-bar>
      <my-scroll-top></my-scroll-top>
      <my-audio></my-audio>
    </el-main>
    <el-footer>
      <my-footer></my-footer>
    </el-footer>
  </el-container>
</template>

<script lang="ts" setup>
import { getCurrentInstance } from "vue";
import MyHeader from "@/components/layouts/MyHeader.vue";
import MyCurrentPlay from "@/components/layouts/MyCurrentPlay.vue";
import MyPlayBar from "@/components/layouts/MyPlayBar.vue";
import MyScrollTop from "@/components/layouts/MyScrollTop.vue";
import MyFooter from "@/components/layouts/MyFooter.vue";
import MyAudio from "@/components/layouts/MyAudio.vue";

const { proxy } = getCurrentInstance();

// 页面刷新时，将store中的数据替换为sessionStorage中的数据
if (sessionStorage.getItem("dataStore")) {
  proxy.$store.replaceState(Object.assign({}, proxy.$store.state, JSON.parse(sessionStorage.getItem("dataStore"))));
}

// 页面关闭时，将store中的数据保存到sessionStorage中
window.addEventListener("beforeunload", () => {
  sessionStorage.setItem("dataStore", JSON.stringify(proxy.$store.state));
});
</script>

<style lang="scss" scoped>
@import "@/assets/css/var.scss";
@import "@/assets/css/global.scss";

.el-container {
  min-height: calc(100% - 60px);
}
.el-header {
  padding: 0;
}
.el-main {
  padding-left: 0;
  padding-right: 0;
}
</style>
