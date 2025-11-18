<template>
  <div class="play-list">
    <div class="play-title" v-if="title">{{ title }}</div>
    <ul class="play-body">
      <li class="card-frame" v-for="(item, index) in playList" :key="index">
        <div class="card" @click="goAblum(item)">
          <el-image class="card-img" fit="contain" :src="attachImageUrl(item.pic)" />
          <div class="mask" @click="goAblum(item)">
            <my-icon class="mask-icon" :icon="BOFANG"></my-icon>
          </div>
        </div>
        <p class="card-name">{{ item.name || item.title }}</p>
      </li>
    </ul>
  </div>
</template>

<script lang="ts">
import { defineComponent, getCurrentInstance } from "vue";
import { useStore } from "vuex";

import MyIcon from "@/components/layouts/MyIcon.vue";
import mixin from "@/mixins/mixin";
import { Icon } from "@/enums";
import { HttpManager } from "@/api";

export default defineComponent({
  name: "PlayList",
  components: {
    MyIcon
  },
  props: {
    title: String,
    playList: {
      type: Array,
      default: () => []
    },
    path: String,
  },
  setup(props) {
    const { proxy } = getCurrentInstance();
    const store = useStore();
    const { routerManager } = mixin();

    const goAblum = (item: any) => {
      store.commit("setSongDetails", item);
      routerManager(props.path, { path: `/${props.path}/${item.id}` });
    };

    return {
      BOFANG: Icon.BOFANG,
      goAblum,
      attachImageUrl: HttpManager.attachImageUrl,
    };
  },
});
</script>

<style lang="scss" scoped>
@import "@/assets/css/var.scss";

.play-list {
  .play-title {
    height: 2rem;
    line-height: 2rem;
    font-size: 1.2rem;
    color: $color-black;
    font-weight: 600;
  }
  .play-body {
    display: flex;
    flex-wrap: wrap;
    li {
      margin: 0 1rem 1rem 0;
      width: calc(20% - 1rem);
      .card {
        position: relative;
        width: 100%;
        aspect-ratio: 1/1;
        border-radius: 5px;
        overflow: hidden;
        .card-img {
          width: 100%;
          height: 100%;
        }
        .mask {
          position: absolute;
          top: 0;
          left: 0;
          width: 100%;
          height: 100%;
          background: rgba(0, 0, 0, 0.5);
          display: flex;
          justify-content: center;
          align-items: center;
          opacity: 0;
          transition: opacity 0.3s;
          .mask-icon {
            width: 3rem;
            height: 3rem;
            color: #fff;
          }
        }
        &:hover .mask {
          opacity: 1;
        }
      }
      .card-name {
        margin-top: 0.5rem;
        font-size: 0.9rem;
        color: $color-black;
        display: -webkit-box;
        -webkit-line-clamp: 1;
        -webkit-box-orient: vertical;
        overflow: hidden;
        text-overflow: ellipsis;
      }
    }
  }
}

@media screen and (min-width: $md) and (max-width: $lg) {
  .play-list {
    .play-body {
      li {
        width: calc(25% - 1rem);
      }
    }
  }
}

@media screen and (min-width: $sm) and (max-width: $md) {
  .play-list {
    .play-body {
      li {
        width: calc(33.33% - 1rem);
      }
    }
  }
}

@media screen and (max-width: $sm) {
  .play-list {
    .play-body {
      li {
        width: calc(50% - 1rem);
        margin-right: 1rem;
        margin-bottom: 1rem;
      }
    }
  }
}
</style>
