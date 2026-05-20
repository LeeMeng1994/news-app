<template>
  <view class="container">
    <scroll-view class="content-scroll" scroll-y>
      <!-- 标题 -->
      <view class="header">
        <text class="title">{{ news.title }}</text>
        <view class="meta">
          <text class="source">{{ news.source && news.source.name }}</text>
          <text class="time">{{ formatTime(news.publishedAt) }}</text>
        </view>
      </view>

      <!-- 图片 -->
      <image
        v-if="news.urlToImage"
        class="news-image"
        :src="news.urlToImage"
        mode="widthFix"
      />

      <!-- 摘要/内容 -->
      <view class="article">
        <text class="description">{{ news.description || '暂无摘要' }}</text>
        <view class="divider"></view>
        <view class="read-original" @click="openOriginal">
          <text class="read-original-text">📖 点击阅读原文</text>
          <text class="read-original-url">{{ news.url }}</text>
        </view>
      </view>



      <!-- 底部占位 -->
      <view style="height: 120rpx;"></view>
    </scroll-view>

    <!-- 底部按钮 -->
    <view class="footer">
      <view class="btn fav-btn" @click="toggleFavorite">
        <text :class="isFav ? 'fav-active' : 'fav-normal'">
          {{ isFav ? '★' : '☆' }}
        </text>
        <text class="btn-text">{{ isFav ? '已收藏' : '收藏' }}</text>
      </view>
      <view class="btn read-btn" @click="openOriginal">
        <text>📖</text>
        <text class="btn-text">查看原文</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      news: {},
      isFav: false,
      favorites: [],

    }
  },

  onLoad(options) {
    // 解析传递的新闻数据
    if (options.data) {
      try {
        this.news = JSON.parse(decodeURIComponent(options.data))
      } catch (e) {
        this.news = { title: '加载失败' }
      }
    } else {
      // 兼容旧版 url 参数
      this.news = {
        title: options.title || '新闻详情',
        url: decodeURIComponent(options.url || ''),
        source: { name: '未知来源' },
        publishedAt: new Date().toISOString()
      }
    }
    this.loadFavorites()
  },

  methods: {
    loadFavorites() {
      try {
        const favs = uni.getStorageSync('favorites')
        this.favorites = favs ? JSON.parse(favs) : []
        this.isFav = this.favorites.some(f => f.title === this.news.title)
      } catch (e) {
        this.favorites = []
      }
    },

    toggleFavorite() {
      const index = this.favorites.findIndex(f => f.title === this.news.title)
      if (index > -1) {
        this.favorites.splice(index, 1)
        this.isFav = false
        uni.showToast({ title: '已取消收藏', icon: 'none' })
      } else {
        this.favorites.push(this.news)
        this.isFav = true
        uni.showToast({ title: '已收藏', icon: 'success' })
      }
      uni.setStorageSync('favorites', JSON.stringify(this.favorites))
    },

    openOriginal() {
      const url = this.news.url
      if (!url || url === '#') {
        uni.showToast({ title: '暂无原文链接', icon: 'none' })
        return
      }
      // #ifdef APP-PLUS
      plus.runtime.openURL(url)
      // #endif
      // #ifdef H5
      const newWindow = window.open(url, '_blank')
      if (!newWindow || newWindow.closed) {
        uni.showModal({
          title: '跳转提示',
          content: '浏览器拦截了弹窗，是否直接跳转？',
          success: (res) => {
            if (res.confirm) {
              window.location.href = url
            }
          }
        })
      }
      // #endif
      // #ifdef MP-WEIXIN
      uni.setClipboardData({
        data: url,
        success: () => {
          uni.showToast({ title: '链接已复制', icon: 'success' })
        }
      })
      // #endif
    },

    formatTime(isoString) {
      if (!isoString) return ''
      const date = new Date(isoString)
      return `${date.getFullYear()}-${(date.getMonth() + 1).toString().padStart(2, '0')}-${date.getDate().toString().padStart(2, '0')}`
    }
  }
}
</script>

<style scoped>
.container {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #fff;
}

.content-scroll {
  flex: 1;
}

.header {
  padding: 30rpx;
}

.title {
  font-size: 40rpx;
  font-weight: bold;
  color: #333;
  line-height: 1.5;
  display: block;
}

.meta {
  margin-top: 20rpx;
  display: flex;
  align-items: center;
}

.source {
  font-size: 26rpx;
  color: #E53935;
  margin-right: 20rpx;
}

.time {
  font-size: 24rpx;
  color: #999;
}

.news-image {
  width: 100%;
  max-height: 400rpx;
}

.article {
  padding: 30rpx;
}

.description {
  font-size: 32rpx;
  color: #333;
  line-height: 1.8;
  display: block;
}

.divider {
  height: 2rpx;
  background: #eee;
  margin: 40rpx 0;
}

.placeholder {
  font-size: 28rpx;
  color: #999;
  text-align: center;
  display: block;
}

.footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 100rpx;
  background: #fff;
  border-top: 1rpx solid #eee;
  display: flex;
  align-items: center;
  padding: 0 30rpx;
  padding-bottom: env(safe-area-inset-bottom);
}

.btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 70rpx;
  border-radius: 35rpx;
  margin: 0 10rpx;
}

.btn-text {
  font-size: 28rpx;
  margin-left: 10rpx;
}

.fav-btn {
  background: #F5F5F5;
}

.fav-normal {
  font-size: 32rpx;
  color: #999;
}

.fav-active {
  font-size: 32rpx;
  color: #FFD700;
}

.read-btn {
  background: #E53935;
  color: #fff;
}

.read-original {
  padding: 40rpx 30rpx;
  background: #F5F5F5;
  border-radius: 16rpx;
  text-align: center;
}

.read-original-text {
  font-size: 32rpx;
  color: #E53935;
  font-weight: bold;
  display: block;
}

.read-original-url {
  font-size: 24rpx;
  color: #999;
  margin-top: 16rpx;
  display: block;
  word-break: break-all;
}
</style>
