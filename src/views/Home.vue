<template>
  <!--轮播图-->
  <el-carousel v-if="swiperList.length" class="swiper-container" height="400px" :interval="4000">
    <el-carousel-item v-for="(item, index) in swiperList" :key="index">
      <img :src="HttpManager.attachImageUrl(item.pic)" class="banner-img" />
    </el-carousel-item>
  </el-carousel>
  <!--热门歌单-->
  <play-list class="play-list-container" title="歌单" path="song-sheet-detail" :playList="songList"></play-list>
  <!--热门歌手-->
  <play-list class="play-list-container" title="歌手" path="singer-detail" :playList="singerList"></play-list>
</template>

<script lang="ts" setup>
import { ref, onMounted } from "vue";

import PlayList from "@/components/PlayList.vue";
import {  NavName } from "@/enums";
import { HttpManager } from "@/api";
import mixin from "@/mixins/mixin";

const songList = ref([]); // 歌单列表
const singerList = ref([]); // 歌手列表
const swiperList = ref([]);// 轮播图 每次都在进行查询
const { changeIndex } = mixin();

// 默认轮播图数据，当获取失败时使用
const defaultBannerList = [
  { id: 1, pic: '@/assets/images/default.png' }, // 将使用默认占位图
  { id: 2, pic: '@/assets/images/default.png' },
  { id: 3, pic: '@/assets/images/default.png' }
];

try {
  HttpManager.getBannerList()
    .then((res) => {
      const data = (res as ResponseBody).data;
      // 确保数据存在且为数组
      if (data && Array.isArray(data) && data.length > 0) {
        swiperList.value = data.sort();
      } else {
        // 如果返回的数据为空，使用默认数据
        swiperList.value = defaultBannerList;
      }
    })
    .catch((error) => {
      console.error('获取轮播图失败:', error);
      // 请求失败时使用默认数据
      swiperList.value = defaultBannerList;
    });

  HttpManager.getSongList().then((res) => {
    songList.value = (res as ResponseBody).data.sort().slice(0, 10);
  });

  HttpManager.getAllSinger().then((res) => {
    singerList.value = (res as ResponseBody).data.sort().slice(0, 10);
  });

  onMounted(() => {
    changeIndex(NavName.Home);
  });
} catch (error) {
  console.error(error);
}
</script>

<style lang="scss" scoped>
@import "@/assets/css/var.scss";

/*轮播图*/
.swiper-container {
  width: 100%;
  margin: auto;
  padding-top: 20px;
  .banner-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
}

.el-slider__runway {
  background-color: $color-blue;
}
</style>
