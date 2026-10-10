<template>
  <div class="action-panel">
    <div
      :class="[
        'iconfont icon-like-solid',
        videoInfo.likeCountActive ? 'active' : '',
      ]"
      @click="userAction('VIDEO_LIKE')"
    >
      {{ videoInfo.likeCount }}
    </div>
    <div
      :class="[
        'iconfont icon-toubi',
        videoInfo.coinCountActive ? 'active' : '',
      ]"
      @click="userActionCoin('VIDEO_COIN')"
    >
      {{ videoInfo.coinCount }}
    </div>
    <div
      :class="[
        'iconfont icon-collection-solid',
        videoInfo.collectCountActive ? 'active' : '',
      ]"
      @click="userAction('VIDEO_COLLECT')"
    >
      {{ videoInfo.collectCount }}
    </div>
  </div>
  <VideoCoin ref="videoCoinRef"></VideoCoin>
</template>

<script setup>
import VideoCoin from "./VideoCoin.vue";
import { doUserAction } from "@/utils/Api.js";
import { ACTION_TYPE } from "@/utils/Constants";

import { useLoginStore } from "@/stores/loginStore";
const loginStore = useLoginStore();

import { ref, reactive, getCurrentInstance, nextTick, inject } from "vue";
const { proxy } = getCurrentInstance();
import { useRoute, useRouter } from "vue-router";
const route = useRoute();
const router = useRouter();

const videoInfo = inject("videoInfo");

const userAction = (type) => {
  if (Object.keys(loginStore.userInfo).length == 0) {
    loginStore.setLogin(true);
    return;
  }
  doUserAction(
    {
      videoId: route.params.videoId,
      actionType: ACTION_TYPE[type].value,
    },
    () => {
      if (type == "VIDEO_LIKE") {
        if (videoInfo.value.likeCountActive) {
          videoInfo.value.likeCountActive = false;
          videoInfo.value.likeCount--;
        } else {
          videoInfo.value.likeCountActive = true;
          videoInfo.value.likeCount++;
        }
      } else if (type == "VIDEO_COLLECT") {
        if (videoInfo.value.collectCountActive) {
          videoInfo.value.collectCountActive = false;
          videoInfo.value.collectCount--;
        } else {
          videoInfo.value.collectCountActive = true;
          videoInfo.value.collectCount++;
        }
      }
    }
  );
};

const videoCoinRef = ref();
const userActionCoin = () => {
  if (Object.keys(loginStore.userInfo).length == 0) {
    loginStore.setLogin(true);
    return;
  }
  if (videoInfo.value.coinCountActive) {
    proxy.Message.warning("对本稿件的投币枚数已用完");
    return;
  }
  videoCoinRef.value.show();
};
</script>

<style lang="scss" scoped>
.action-panel {
  display: flex;
  align-items: center;
  border-bottom: 1px solid var(--border-color);
  padding: 20px 0px;
  .iconfont {
    cursor: pointer;
    color: var(--gray-600);
    display: flex;
    align-items: center;
    margin-right: 40px;
    transition: all 0.2s ease;
    font-weight: 500;
    &::before {
      margin-right: 10px;
      font-size: 35px;
    }

    &:hover {
      color: var(--gray-700);
      transform: translateY(-1px);
    }
  }
  .active {
    &::before {
      color: var(--like-color) !important;
    }
    color: var(--like-color) !important;
  }
}
</style>
