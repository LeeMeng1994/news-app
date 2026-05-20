<template>
  <view class="container">
    <view class="header">
      <text class="title">我的收藏</text>
      <text class="count">{{ favorites.length }} 条</text>
    </view>

    <scroll-view class="news-list" scroll-y>
      <view
        v-for="(item, index) in favorites"
        :key="index"
        class="news-item"
        @click="goDetail(item)"
      >
        <image
          v-if="item.urlToImage"
          class="news-image"
          :src="item.urlToImage"
          mode="aspectFill"
        />
        <view class="news-content" :class="{ 'no-image': !item.urlToImage }">
          <text class="news-title">{{ item.title }}</text>
          <view class="news-meta">
            <text class="news-source">{{ item.source.name }}</text>
            <text class="news-time">{{ formatTime(item.publishedAt) }}</text>
          </view>
        </view>
        <view class="delete-btn" @click.stop="removeFavorite(index)">
          <text>🗑️</text>
        </view>
      </view>

      <view v-if="favorites.length === 0" class="empty-state">
        <text class="empty-icon">⭐</text>
        <text class="empty-text">暂无收藏</text>
        <text class="empty-tip">点击首页新闻的 ☆ 即可收藏</text>
      </view>
    </scroll-view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      favorites: []
    }
  },

  onShow() {
    this.loadFavorites()
  },

  methods: {
    loadFavorites() {
      try {
        const favs = uni.getStorageSync('favorites')
        this.favorites = favs ? JSON.parse(favs) : []
      } catch (e) {
        this.favorites = []
      }
    },

    removeFavorite(index) {
      uni.showModal({
        title: '确认删除',
        content: '确定取消收藏这条新闻？',
        success: (res) => {
          if (res.confirm) {
            this.favorites.splice(index, 1)
            uni.setStorageSync('favorites', JSON.stringify(this.favorites))
            uni.showToast({ title: '已删除', icon: 'success' })
          }
        }
      })
    },

    goDetail(item) {
      const data = encodeURIComponent(JSON.stringify(item))
      uni.navigateTo({
        url: `/pages/detail/detail?data=${data}`
      })
    },

    formatTime(isoString) {
      const date = new Date(isoString)
      return (date.getMonth() + 1) + '/' + date.getDate()
    }
  }
}
</script>

<style scoped>
.container {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  padding: 30rpx;
  background: #E53935;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.title {
  font-size: 36rpx;
  color: #fff;
  font-weight: bold;
}

.count {
  font-size: 26rpx;
  color: rgba(255, 255, 255, 0.8);
}

.news-list {
  flex: 1;
  padding: 20rpx;
}

.news-item {
  background: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-bottom: 20rpx;
  display: flex;
  align-items: flex-start;
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.06);
}

.news-image {
  width: 200rpx;
  height: 150rpx;
  border-radius: 12rpx;
  margin-right: 20rpx;
  flex-shrink: 0;
}

.news-content {
  flex: 1;
  min-width: 0;
}

.news-content.no-image {
  margin-right: 60rpx;
}

.news-title {
  font-size: 30rpx;
  color: #333;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.news-meta {
  margin-top: 16rpx;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.news-source {
  font-size: 24rpx;
  color: #E53935;
}

.news-time {
  font-size: 24rpx;
  color: #999;
}

.delete-btn {
  padding: 10rpx;
  margin-left: 10rpx;
}

.empty-state {
  text-align: center;
  padding: 200rpx 0;
}

.empty-icon {
  font-size: 100rpx;
  display: block;
}

.empty-text {
  font-size: 32rpx;
  color: #333;
  margin-top: 20rpx;
  display: block;
}

.empty-tip {
  font-size: 26rpx;
  color: #999;
  margin-top: 10rpx;
  display: block;
}
</style>
