<template>
  <view class="container">
    <view class="search-header">
      <view class="search-box">
        <text class="search-icon">🔍</text>
        <textarea
          class="search-input"
          v-model="keyword"
          placeholder="输入关键词搜索"
          auto-height
          confirm-type="search"
          @confirm="doSearch"
        />
        <text v-if="keyword" class="clear-btn" @click="clearSearch">✕</text>
      </view>
      <text class="cancel-btn" @click="goBack">取消</text>
    </view>

    <!-- 搜索历史 -->
    <view v-if="!keyword && history.length > 0" class="history-section">
      <view class="section-header">
        <text class="section-title">搜索历史</text>
        <text class="clear-all" @click="clearHistory">清空</text>
      </view>
      <view class="history-list">
        <text
          v-for="(item, index) in history"
          :key="index"
          class="history-item"
          @click="quickSearch(item)"
        >{{ item }}</text>
      </view>
    </view>

    <!-- 搜索结果 -->
    <scroll-view v-else class="result-list" scroll-y>
      <view
        v-for="(item, index) in results"
        :key="index"
        class="news-item"
        @click="goDetail(item)"
      >
        <view class="news-content">
          <text class="news-title">{{ item.title }}</text>
          <view class="news-meta">
            <text class="news-source">{{ item.source.name }}</text>
            <text class="news-time">{{ formatTime(item.publishedAt) }}</text>
          </view>
        </view>
      </view>

      <view v-if="searched && results.length === 0" class="empty-state">
        <text class="empty-icon">🔍</text>
        <text class="empty-text">未找到相关新闻</text>
      </view>
    </scroll-view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      keyword: '',
      history: [],
      results: [],
      searched: false
    }
  },

  onLoad() {
    this.loadHistory()
  },

  methods: {
    loadHistory() {
      try {
        const h = uni.getStorageSync('searchHistory')
        this.history = h ? JSON.parse(h) : []
      } catch (e) {
        this.history = []
      }
    },

    saveHistory() {
      uni.setStorageSync('searchHistory', JSON.stringify(this.history))
    },

    doSearch() {
      if (!this.keyword.trim()) return

      // 添加到历史
      const k = this.keyword.trim()
      const idx = this.history.indexOf(k)
      if (idx > -1) this.history.splice(idx, 1)
      this.history.unshift(k)
      if (this.history.length > 10) this.history.pop()
      this.saveHistory()

      // 模拟搜索
      this.searched = true
      this.results = this.getMockResults(k)
    },

    getMockResults(keyword) {
      const allNews = [
        { title: '人工智能技术突破性进展', source: { name: '科技日报' }, publishedAt: '2026-04-20', url: '#' },
        { title: '全球气候变化会议达成新共识', source: { name: '环球时报' }, publishedAt: '2026-04-19', url: '#' },
        { title: '新能源汽车销量创新高', source: { name: '新华社' }, publishedAt: '2026-04-18', url: '#' },
        { title: 'SpaceX 成功发射新一代通信卫星', source: { name: 'BBC' }, publishedAt: '2026-04-17', url: '#' },
        { title: '科学家发现新型抗癌药物', source: { name: 'CNN' }, publishedAt: '2026-04-16', url: '#' },
        { title: '数字货币市场波动加剧', source: { name: '路透社' }, publishedAt: '2026-04-15', url: '#' },
        { title: '5G 网络覆盖范围扩大', source: { name: '科技日报' }, publishedAt: '2026-04-14', url: '#' },
        { title: '量子计算机取得重大突破', source: { name: '新华社' }, publishedAt: '2026-04-13', url: '#' }
      ]

      return allNews.filter(n => n.title.toLowerCase().includes(keyword.toLowerCase()))
    },

    quickSearch(keyword) {
      this.keyword = keyword
      this.doSearch()
    },

    clearSearch() {
      this.keyword = ''
      this.results = []
      this.searched = false
    },

    clearHistory() {
      uni.showModal({
        title: '确认清空',
        content: '确定清空所有搜索历史？',
        success: (res) => {
          if (res.confirm) {
            this.history = []
            this.saveHistory()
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

    goBack() {
      uni.navigateBack()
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
  background: #F5F5F5;
}

.search-header {
  padding: 20rpx 30rpx;
  background: #E53935;
  display: flex;
  align-items: center;
}

.search-box {
  flex: 1;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 40rpx;
  padding: 16rpx 24rpx;
  display: flex;
  align-items: center;
}

.search-icon {
  font-size: 28rpx;
  margin-right: 10rpx;
}

.search-input {
  flex: 1;
  font-size: 28rpx;
  color: #333;
  height: 40rpx;
  min-height: 40rpx;
  line-height: 40rpx;
}

.clear-btn {
  font-size: 24rpx;
  color: #999;
  padding: 0 10rpx;
}

.cancel-btn {
  color: #fff;
  font-size: 28rpx;
  margin-left: 20rpx;
}

.history-section {
  padding: 30rpx;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20rpx;
}

.section-title {
  font-size: 30rpx;
  color: #333;
  font-weight: bold;
}

.clear-all {
  font-size: 26rpx;
  color: #999;
}

.history-list {
  display: flex;
  flex-wrap: wrap;
}

.history-item {
  background: #fff;
  padding: 16rpx 30rpx;
  border-radius: 30rpx;
  font-size: 26rpx;
  color: #666;
  margin-right: 20rpx;
  margin-bottom: 20rpx;
}

.result-list {
  flex: 1;
  padding: 20rpx;
}

.news-item {
  background: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-bottom: 20rpx;
}

.news-title {
  font-size: 30rpx;
  color: #333;
  line-height: 1.5;
}

.news-meta {
  margin-top: 16rpx;
  display: flex;
  justify-content: space-between;
}

.news-source {
  font-size: 24rpx;
  color: #E53935;
}

.news-time {
  font-size: 24rpx;
  color: #999;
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
  font-size: 28rpx;
  color: #999;
  margin-top: 20rpx;
  display: block;
}
</style>
