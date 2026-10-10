<template>
  <div :class="['header-bar', 'header-bar-' + theme]">
    <div class="menu">
      <el-popover
        :width="categoryPartCount * (150 + 21) + 24"
        trigger="hover"
        :show-arrow="false"
        :offset="22"
        placement="bottom-start"
      >
        <template #reference>
          <router-link class="iconfont icon-logo menu-item" to="/"
            >首页</router-link
          >
        </template>
        <div class="nav-list">
          <div class="nav-part" v-for="index in categoryPartCount" :key="index">
            <router-link
              class="nav-item"
              v-for="item in categoryStore.categoryList.slice(
                (index - 1) * partCount,
                (index - 1) * partCount + partCount
              )"
              :key="item.categoryCode"
              :to="`/v/${item.categoryCode}`"
            >
              <span class="icon" v-if="item.icon">
                <img :src="`${proxy.Api.sourcePath}${item.icon}`" />
              </span>
              <span class="category-name">{{ item.categoryName }}</span>
            </router-link>
          </div>
        </div>
      </el-popover>
    </div>
    <div class="search-body">
      <div class="search-panel" @click.stop v-if="route.path != '/search'">
        <div class="search-panel-inner">
          <div :class="['input-panel', showHistory ? 'focus-input' : '']">
            <input
              @focus="onSearchFocus"
              v-model="keyword"
              ref="searchInputRef"
              :placeholder="placeholder"
              @keyup.enter="search"
            />
            <div class="iconfont icon-search" @click="search"></div>
          </div>
          <div class="history-panel" v-if="showHistory">
            <div class="search-title">
              <div class="title">搜索历史</div>
              <div class="btn-clean" @click="searchHistoryStore.cleanHistory()">
                清空
              </div>
            </div>
            <div class="search-tag-list">
              <el-tag
                v-for="tag in searchHistoryStore.searchHistory"
                :key="tag.name"
                closable
                type="info"
                class="search-tag"
                @click="searchKeyword(tag)"
                @close="searchHistoryStore.delHistory(tag)"
                >{{ tag }}</el-tag
              >
            </div>
            <div class="hot-search-title">热搜</div>
            <div class="hot-search-list">
              <div
                class="search-item"
                v-for="(item, index) in hotSearchList"
                :key="index"
                @click="searchKeyword(item)"
              >
                {{ index + 1 }} {{ item }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="user-panel">
      <div class="user-avatar">
        <template v-if="Object.keys(loginStore.userInfo).length > 0">
          <Avatar
            class="avatar"
            :avatar="loginStore.userInfo.avatar"
            :userId="loginStore.userInfo.userId"
            :width="35"
            :lazy="false"
            @mouseover="getCountInfo"
          >
          </Avatar>
          <div class="user-info-panel">
            <div class="nick-name">{{ loginStore.userInfo.nickName }}</div>
            <div class="count-info">
              <div class="count-info-item">
                <div class="count-value">
                  {{ userCountInfo.focusCount }}
                </div>
                <div class="count-title">关注</div>
              </div>
              <div class="count-info-item">
                <div class="count-value">
                  {{ userCountInfo.fansCount }}
                </div>
                <div class="count-title">粉丝</div>
              </div>
              <div class="count-info-item">
                <div class="count-value">
                  {{ userCountInfo.currentCoinCount }}
                </div>
                <div class="count-title">硬币</div>
              </div>
            </div>
            <router-link
              :to="`/user/${loginStore.userInfo.userId}`"
              class="item iconfont icon-user"
            >
              <span class="item-name">个人中心</span>
              <span class="iconfont icon-left"></span>
            </router-link>
            <router-link to="/ucenter/video" class="item iconfont icon-play">
              <span class="item-name">投稿管理</span>
              <span class="iconfont icon-left"></span>
            </router-link>
            <div class="logout item iconfont icon-logout" @click="logout">
              退出登录
            </div>
          </div>
        </template>
        <Avatar
          v-if="Object.keys(loginStore.userInfo).length == 0"
          @click="loginHandler"
          :width="35"
          :lazy="false"
        ></Avatar>
      </div>
      <div class="user-panel-item" @click="navJump('/message')">
        <el-badge
          :value="loginStore.messageNoReadCount"
          :hidden="loginStore.messageNoReadCount == 0"
        >
          <div class="iconfont icon-message"></div>
        </el-badge>
        <div>消息</div>
      </div>

      <div
        class="user-panel-item"
        @click="navJump(`/user/${loginStore.userInfo.userId}/collection`)"
      >
        <div class="iconfont icon-collection"></div>
        <div>收藏</div>
      </div>
      <div class="user-panel-item" @click="navJump('/history')">
        <div class="iconfont icon-history"></div>
        <div>历史</div>
      </div>
      <div class="user-panel-item" @click="navJump('/ucenter/home')">
        <div class="iconfont icon-light"></div>
        <div>创作中心</div>
      </div>
      <div class="btn-upload">
        <el-button
          type="primary"
          @click="navJump('/ucenter/postVideo')"
          size="large"
        >
          <span class="iconfont icon-upload"></span>
          <span>投稿</span>
        </el-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { mitter } from "@/eventbus/eventBus.js";
import {
  ref,
  reactive,
  getCurrentInstance,
  nextTick,
  onMounted,
  onUnmounted,
  inject,
  computed,
  watch,
} from "vue";

const props = defineProps({
  theme: {
    type: String,
    default: "light", //"light" 白色  dark://黑色
  },
  hotSearchList: {
    type: Array,
    default: [],
  },
});

const { proxy } = getCurrentInstance();
import { useRoute, useRouter } from "vue-router";
const route = useRoute();
const router = useRouter();
import { useLoginStore } from "@/stores/loginStore.js";
const loginStore = useLoginStore();

import { useCategoryStore } from "@/stores/categoryStore.js";
const categoryStore = useCategoryStore();

import { useSearchHistoryStore } from "@/stores/searchHisotryStore.js";
const searchHistoryStore = useSearchHistoryStore();

const userCountInfo = ref({});
const getCountInfo = async () => {
  let result = await proxy.Request({
    url: proxy.Api.getUserCountInfo,
  });
  if (!result) {
    return;
  }
  userCountInfo.value = result.data;
};

//分类列表
const partCount = 5;
const categoryPartCount = computed(() => {
  const count = Math.ceil(categoryStore.categoryList.length / partCount);
  return count;
});

const loginHandler = () => {
  if (Object.keys(loginStore.userInfo).length == 0) {
    loginStore.setLogin(true);
    return;
  }
};

const placeholder = ref("clicli");
const keyword = ref();

//历史搜索
const searchKeyword = (keyword) => {
  router.push({
    path: "/search",
    query: {
      keyword,
    },
  });
};

const search = () => {
  if (!keyword.value) {
    keyword.value = placeholder.value;
  }
  router.push({
    path: "/search",
    query: {
      keyword: keyword.value,
    },
  });
};

const showHistory = ref(false);
const onSearchFocus = () => {
  showHistory.value = true;
};

const searchInputRef = ref();
onMounted(() => {
  document.addEventListener("click", () => {
    showHistory.value = false;
  });
  mitter.on("windowScroll", () => {
    if (showHistory.value) {
      //滚动的时候手动blur否则光标没移除，再次点击下拉搜索不弹出
      searchInputRef.value.blur();
      showHistory.value = false;
    }
  });
});

onUnmounted(() => {
  mitter.off("windowScroll");
});

const navJump = (url) => {
  if (Object.keys(loginStore.userInfo).length == 0) {
    loginStore.setLogin(true);
    return;
  }
  window.open(url, "_blank");
};

//退出
const logout = () => {
  proxy.Confirm({
    message: "确定要退出?",
    okfun: async () => {
      let result = await proxy.Request({
        url: proxy.Api.logout,
      });
      if (!result) {
        return;
      }
      loginStore.saveUserInfo({});
    },
  });
};
</script>

<style lang="scss" scoped>
.header-bar {
  width: 100%;
  height: 64px;
  padding: 0px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
  transition: all 0.3s ease;
  .menu {
    display: flex;
    align-items: center;
    min-width: 200px;
    a {
      text-decoration: none;
    }
    .menu-item {
      padding-right: 24px;
      font-size: 16px;
      font-weight: 600;
      color: var(--gray-700);
      transition: color 0.2s ease;
      &:hover {
        color: var(--primary);
      }
    }
    .icon-logo {
      font-size: 18px;
      &::before {
        float: left;
        margin-top: -3px;
        font-size: 28px;
        margin-right: 8px;
        color: var(--primary);
      }
    }
  }
  .search-body {
    color: var(--gray-600);
    flex: 1;
    max-width: 600px;
    margin: 0 40px;
    display: flex;
    align-items: center;
    .search-panel {
      position: relative;
      width: 100%;
      .search-panel-inner {
        width: 100%;
        position: relative;
        border: 1px solid var(--border-color);
        border-radius: var(--radius-xl);
        background: var(--bg-primary);
        overflow: visible;
        z-index: 1001;
        box-shadow: var(--shadow-sm);
        transition: all 0.2s ease;
        &:hover {
          box-shadow: var(--shadow-md);
        }
        .input-panel {
          display: flex;
          align-items: center;
          background: transparent;
          height: 44px;
          input {
            flex: 1;
            border: none;
            background: transparent;
            padding: 12px 16px;
            font-size: 14px;
            color: var(--text);
            &::placeholder {
              color: var(--gray-400);
            }
            &:focus {
              outline: none;
            }
          }
          .iconfont {
            font-size: 18px;
            margin-right: 12px;
            color: var(--gray-500);
            width: 32px;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: var(--radius-md);
            cursor: pointer;
            transition: all 0.2s ease;
            &:hover {
              background: var(--gray-100);
              color: var(--primary);
            }
          }
        }
        .focus-input {
          border-color: var(--primary);
          box-shadow: var(--shadow-md);
        }
        .history-panel {
          position: absolute;
          top: 100%;
          left: 0;
          right: 0;
          background: var(--bg-primary);
          border: 1px solid var(--border-color);
          border-top: none;
          border-radius: 0 0 var(--radius-xl) var(--radius-xl);
          padding: 16px;
          text-align: left;
          box-shadow: var(--shadow-lg);
          z-index: 1002;
          .search-title {
            display: flex;
            justify-content: space-between;
            .title {
              font-size: 16px;
              color: var(--text);
              font-weight: 500;
            }
            .btn-clean {
              cursor: pointer;
              font-size: 13px;
              color: var(--gray-500);
              transition: color 0.2s ease;
              &:hover {
                color: var(--primary);
              }
            }
          }
          .search-tag-list {
            margin-top: 12px;
            .el-tag {
              cursor: pointer;
              margin-right: 8px;
              margin-top: 6px;
              border-radius: var(--radius-2xl);
              :deep(.el-tag__content) {
                text-overflow: ellipsis;
                white-space: nowrap;
                max-width: 200px;
                overflow: hidden;
              }
            }
          }
          .hot-search-title {
            margin-top: 16px;
            font-size: 16px;
            color: var(--text);
            font-weight: 500;
          }
          .hot-search-list {
            margin-top: 8px;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            .search-item {
              width: 50%;
              padding: 10px 8px;
              overflow: hidden;
              text-overflow: ellipsis;
              white-space: nowrap;
              border-radius: 8px;
              transition: background 0.2s ease;
              color: var(--gray-600);
              &:hover {
                background: var(--gray-100);
                cursor: pointer;
                color: var(--text);
              }
            }
          }
        }
      }
    }
  }

  .user-panel {
    display: flex;
    align-items: center;
    min-width: 350px;
    justify-content: flex-end;
    gap: 16px;
    .user-avatar {
      position: relative;
      overflow: hidden;
      width: 35px;
      height: 35px;
      .avatar {
        transition: transform 0.3s;
        position: absolute;
        z-index: 10001;
        left: 0px;
        top: 0px;
      }
      .user-info-panel {
        padding: 10px 20px 10px;
        background: #fff;
        width: 300px;
        position: absolute;
        top: 60px;
        left: -150px;
        border-radius: 5px;
        box-shadow: 0px 0px 12px rgba(0, 0, 0, 0.12);
        z-index: 10000;
        opacity: 0;
        transition: opacity 0.3s;

        .nick-name {
          font-size: 16px;
          text-align: center;
          line-height: 40px;
          color: var(--text3);
        }
        .count-info {
          margin: 10px 0px;
          display: flex;
          justify-content: space-around;
          .count-info-item {
            text-align: center;
            .count-title {
              color: var(--text3);
              margin-top: 5px;
            }
            .count-value {
              text-align: center;
              color: var(--text);
            }
          }
        }
        .item {
          font-size: 14px;
          display: block;
          text-align: left;
          line-height: 40px;
          color: var(--text3);
          padding: 0px 20px;
          text-decoration: none;
          display: flex;
          justify-content: space-between;
          .item-name {
            flex: 1;
          }
          &::before {
            margin-right: 15px;
          }
          &:hover {
            background: #e8e8e8;
            border-radius: 5px;
          }
        }
        .logout {
          display: block;
          margin-top: 10px;
          border-top: 1px solid #ddd;
          cursor: pointer;
        }
      }
      &:hover {
        overflow: visible;
        .avatar {
          transform: scale(2) translateY(10px) translateX(-10px);
        }
        .user-info-panel {
          opacity: 1;
        }
      }
    }

    .user-panel-item {
      text-align: center;
      cursor: pointer;
      padding: 8px 12px;
      border-radius: var(--radius-md);
      transition: all 0.2s ease;
      &:hover {
        background: var(--gray-100);
      }
      .iconfont {
        text-align: center;
        font-size: 18px;
        font-weight: normal;
        margin-bottom: 2px;
        display: block;
      }
      div:last-child {
        font-size: 12px;
        color: var(--gray-600);
      }
    }
    .btn-upload {
      .el-button {
        background: var(--primary);
        border-color: var(--primary);
        border-radius: var(--radius-xl);
        padding: 10px 24px;
        font-weight: 600;
        font-size: 14px;
        transition: all 0.2s ease;
        &:hover {
          background: var(--primary-dark);
          border-color: var(--primary-dark);
          transform: translateY(-2px);
          box-shadow: var(--shadow-md);
        }
        .iconfont {
          &::before {
            margin-right: 8px;
          }
        }
      }
    }
  }
}

.header-bar-light {
  color: var(--gray-700);
  .menu-item {
    color: var(--gray-700);
  }
}

.header-bar-dark {
  color: var(--gray-600);
  background: rgba(255, 255, 255, 0.98);
  .menu-item {
    color: var(--gray-600);
  }
}

.nav-list {
  display: flex;
  .nav-part {
    &:last-child {
      border-right: none;
    }
    padding: 0px 10px;
    border-right: 1px solid #ddd;
    .nav-item {
      display: flex;
      padding: 0px 10px;
      height: 35px;
      border-radius: 3px;
      cursor: pointer;
      align-items: center;
      width: 150px;
      text-decoration: none;
      color: #2f3238;
      &:hover {
        background: #ddd;
      }
      .icon {
        width: 25px;
        height: 25px;
        overflow: hidden;
        margin-right: 5px;
        img {
          width: 100%;
        }
      }
      .category-name {
        flex: 1;
      }
    }
  }
}

/* 响应式导航栏 */
@media (max-width: 1200px) {
  .header-bar {
    padding: 0px 24px;
    .search-body {
      margin: 0 24px;
      max-width: 400px;
    }
    .user-panel {
      min-width: 280px;
      gap: 12px;
    }
  }
}

@media (max-width: 768px) {
  .header-bar {
    padding: 0px 16px;
    .menu {
      min-width: auto;
      .menu-item {
        padding-right: 16px;
        font-size: 14px;
      }
    }
    .search-body {
      margin: 0 16px;
      max-width: 300px;
      .search-panel-inner {
        .input-panel {
          height: 40px;
          input {
            padding: 10px 12px;
            font-size: 13px;
          }
          .iconfont {
            width: 28px;
            height: 28px;
            font-size: 16px;
          }
        }
      }
    }
    .user-panel {
      min-width: 240px;
      gap: 8px;
      .user-panel-item {
        padding: 6px 8px;
        div:last-child {
          display: none;
        }
      }
    }
  }
}

@media (max-width: 480px) {
  .header-bar {
    padding: 0px 12px;
    .search-body {
      margin: 0 8px;
      max-width: 200px;
      .search-panel-inner {
        .input-panel {
          height: 36px;
          input {
            padding: 8px 10px;
            font-size: 12px;
          }
        }
      }
    }
    .user-panel {
      .btn-upload {
        .el-button {
          padding: 8px 16px;
          font-size: 12px;
        }
      }
    }
  }
}
</style>
