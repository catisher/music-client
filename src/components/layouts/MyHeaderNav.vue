<template>
  <ul class="my-header-nav">
    <li :class="{ active: item.name === activeName }" v-for="item in styleList" :key="item.path" @click="handleChangeView(item)">
      {{ item.name }}
    </li>
  </ul>
</template>

<script lang="ts" setup>
import { defineProps, defineEmits } from "vue";

// 使用defineProps定义组件的属性
const props = defineProps<{
  styleList: Array<{ path: string; name: string }>;
  activeName: string;
}>();

// 使用defineEmits定义组件的事件
const emit = defineEmits<{
  (e: 'click', path: string, name: string): void;
}>();

// 处理视图切换的函数
function handleChangeView(item) {
  emit('click', item.path, item.name);
}
</script>

<style lang="scss" scoped>
@import "@/assets/css/var.scss";

li {
  margin: $header-nav-margin;
  padding: $header-nav-padding;
  line-height: 3.3rem;
  color: $color-grey;
  border-bottom: none;
  cursor: pointer;
}

li.active {
  color: $color-black;
  font-weight: 600;
  border-bottom: 5px solid $color-black;
}
</style>
