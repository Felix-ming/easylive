<template>
  <div class="main-container" :style="{
      'max-width': proxy.bodyMaxWidth + 'px',
      'min-width': proxy.bodyMinWidth + 'px',
    }">
    <div class="header" v-show="navActionStore.showHeader" :style="{
        'background-image': `url(${
          backgroundImage
            ? backgroundImage
            : proxy.Utils.getLocalImage('banner_bg.png')
        })`,
      }">
      <LayoutHeader theme="light" :hotSearchList="hotSearchList"></LayoutHeader>
    </div>
    <!--固定在顶部的-->
    <div class="header-fixed" v-show="
        (navActionStore.fixedHeader && showFixedHeader) ||
        navActionStore.forceFixedHeader
      " :style="{
        'max-width': proxy.bodyMaxWidth + 'px',
        'min-width': proxy.bodyMinWidth + 'px',
      }">
      <LayoutHeader theme="dark" :hotSearchList="hotSearchList"></LayoutHeader>
    </div>
    <!--显示fixed分类-->
    <div class="category-fixed" v-show="navActionStore.fixedCategory && showFixedCategory" :style="{
        'max-width': proxy.bodyMaxWidth + 'px',
        'min-width': proxy.bodyMinWidth + 'px',
      }" @mouseover="lineCategoryMouseHandler(1)" @mouseout="lineCategoryMouseHandler(0)">
      <div class="category-fixed-inner">
        <Category :showType="1" :mouseOver="mouseOver"></Category>
      </div>
    </div>
    <div class="body-container" :style="{
        'max-width': proxy.bodyMaxWidth + 'px',
        'min-width': proxy.bodyMinWidth + 'px',
      }">
      <div class="category" v-show="navActionStore.showCategory">
        <Category :showType="0"></Category>
      </div>
      <div class="body-main">
        <router-view></router-view>
      </div>
    </div>
  </div>
  <Account></Account>
</template>

<script setup>
import { mitter } from '@/eventbus/eventBus.js'
import Account from '@/views/account/Account.vue'
import { useNavAction } from '@/stores/navActionStore'
const navActionStore = useNavAction()

import { useLoginStore } from '@/stores/loginStore.js'
const loginStore = useLoginStore()

import { useCategoryStore } from '@/stores/categoryStore.js'
const categoryStore = useCategoryStore()

import Category from './Category.vue'
import LayoutHeader from './LayoutHeader.vue'
import {
  ref,
  reactive,
  getCurrentInstance,
  nextTick,
  onMounted,
  onUnmounted,
  inject,
  watch,
  computed,
} from 'vue'
import { useRouter, useRoute } from 'vue-router'
const { proxy } = getCurrentInstance()
const router = useRouter()
const route = useRoute()
const menuList = ref([
  {
    name: '首页',
    path: '/',
  },
  {
    name: '板块',
    path: '/fishing',
  },
])

const mouseOver = ref(false)
const lineCategoryMouseHandler = (type) => {
  if (type == 1) {
    mouseOver.value = true
  } else {
    mouseOver.value = false
  }
}

const showFixedHeader = ref(0)
const showFixedCategory = ref(false)

const showFixedTopHandler = (curScrollTop) => {
  if (curScrollTop <= 20) {
    showFixedHeader.value = false
  } else {
    showFixedHeader.value = true
  }
  if (curScrollTop > 250) {
    showFixedCategory.value = true
  } else {
    showFixedCategory.value = false
  }
}

onMounted(() => {
  window.addEventListener('scroll', windowScrollHandler)
  window.addEventListener('resize', windowResizeHandler)
})

onUnmounted(() => {
  window.removeEventListener('scroll', windowScrollHandler)
  window.removeEventListener('resize', windowResizeHandler)
})

const windowScrollHandler = () => {
  var curScrollTop = window.scrollY
  showFixedTopHandler(curScrollTop)
  mitter.emit('windowScroll', curScrollTop)
}

const windowResizeHandler = () => {
  mitter.emit('windowResize')
}

const categoryMap = categoryStore.categoryMap

const backgroundImage = computed(() => {
  const background = categoryStore.cureentPCategory
    ? categoryStore.cureentPCategory.background
    : null
  if (background) {
    return proxy.Api.sourcePath + background
  } else {
    return null
  }
})

//热搜
const hotSearchList = ref([])
const getSearchKeywordTop = async () => {
  let result = await proxy.Request({
    url: proxy.Api.getSearchKeywordTop,
  })
  if (!result) {
    return
  }
  hotSearchList.value = result.data
}
getSearchKeywordTop()

//获取消息数
const getNoReadCount = async () => {
  if (Object.keys(loginStore.userInfo).length == 0) {
    return
  }
  let result = await proxy.Request({
    url: proxy.Api.getNoReadCount,
  })
  if (!result) {
    return
  }
  loginStore.saveMessageNoReadCount(result.data)
}
watch(
  () => loginStore.userInfo,
  (newVal, oldVal) => {
    if (newVal) {
      getNoReadCount()
    }
  },
  { immediate: true, deep: true }
)
</script>

<style>
body {
  background: var(--bg-secondary) !important;
}
</style>
<style lang="scss" scoped>
.main-container {
  position: relative;
  margin: 0px auto;
  background: var(--bg-primary);
  min-height: calc(100vh);
  max-width: var(--container-max-width);
  border-radius: var(--radius-2xl) var(--radius-2xl) 0 0;
  box-shadow: var(--shadow-xl);
  overflow: hidden;
  .header {
    margin: 0px auto;
    height: 200px;
    background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 50%, #cbd5e0 100%);
    background-position: center;
    background-repeat: no-repeat;
    width: 100%;
    position: relative;
    border-radius: var(--radius-2xl) var(--radius-2xl) 0 0;
  }

  .header-fixed {
    position: fixed;
    width: 100%;
    z-index: 1001;
    top: 0px;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    height: 64px;
    border-bottom: 1px solid var(--border-color);
    transition: all 0.3s ease;
  }
  .category-fixed {
    position: fixed;
    z-index: 1000;
    top: 64px;
    width: 100%;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    padding: 12px 150px;
    border-bottom: 1px solid var(--border-light);
    .category-fixed-inner {
      margin: 0px auto;
    }
  }
  .body-container {
    padding: 0px var(--bodyPadding);
    .category {
      margin-top: var(--content-gap);
      padding: var(--container-padding);
      background: var(--bg-primary);
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow-sm);
      border: 1px solid var(--border-light);
    }
  }
}

@media screen and (max-width: 1500px) {
  .main-container {
    .body-container {
      padding: 0px 40px;
    }
    .category-fixed {
      padding: var(--radius-lg) 40px;
    }
  }
}

@media screen and (max-width: 768px) {
  .main-container {
    .body-container {
      padding: 0px var(--radius-xl);
    }
    .category-fixed {
      padding: var(--radius-lg) var(--radius-xl);
    }
  }
}
</style>