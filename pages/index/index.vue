<template>
  <view class="container">
    <!-- 搜索栏 -->
    <view class="search-bar" @click="goSearch">
      <view class="search-input">
        <text class="search-icon">🔍</text>
        <text class="search-placeholder">搜索新闻</text>
      </view>
    </view>

    <!-- 分类标签 -->
    <scroll-view class="category-scroll" scroll-x show-scrollbar="false">
      <view
        v-for="(cat, index) in categories"
        :key="index"
        class="category-item"
        :class="{ active: currentCategory === cat.key }"
        @click="switchCategory(cat.key)"
      >
        <text>{{ cat.name }}</text>
      </view>
    </scroll-view>

    <!-- 新闻列表 -->
    <scroll-view
      class="news-list"
      scroll-y
      refresher-enabled
      :refresher-triggered="refreshing"
      @refresherrefresh="onRefresh"
      @scrolltolower="loadMore"
    >
      <view
        v-for="(item, index) in newsList"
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
        <view class="fav-btn" @click.stop="toggleFavorite(item)">
          <text :class="isFavorited(item) ? 'fav-active' : 'fav-normal'">
            {{ isFavorited(item) ? '★' : '☆' }}
          </text>
        </view>
      </view>

      <!-- 加载状态 -->
      <view class="load-more">
        <text v-if="loading">加载中...</text>
        <text v-else-if="noMore">没有更多了</text>
      </view>

      <!-- 空状态 -->
      <view v-if="newsList.length === 0 && !loading" class="empty-state">
        <text class="empty-icon">📰</text>
        <text class="empty-text">暂无新闻</text>
      </view>
    </scroll-view>
  </view>
</template>

<script>
const API_KEY = '0f2d314f19d84aa26a99d35a59d219de'
// #ifdef H5
const API_BASE = '/juhe/toutiao/index'
// #endif
// #ifndef H5
const API_BASE = 'http://v.juhe.cn/toutiao/index'
// #endif

export default {
  data() {
    return {
      categories: [
        { key: 'general', name: '综合' },
        { key: 'technology', name: '科技' },
        { key: 'business', name: '财经' },
        { key: 'sports', name: '体育' },
        { key: 'entertainment', name: '娱乐' },
        { key: 'health', name: '健康' },
        { key: 'science', name: '科学' }
      ],
      currentCategory: 'general',
      newsList: [],
      page: 1,
      pageSize: 10,
      loading: false,
      refreshing: false,
      noMore: false,
      favorites: []
    }
  },

  onLoad() {
    this.loadFavorites()
    this.fetchNews()
  },

  onShow() {
    this.loadFavorites()
  },

  methods: {
    // 获取新闻列表
    async fetchNews(isRefresh = false) {
      if (this.loading) return
      this.loading = true

      if (isRefresh) {
        this.page = 1
        this.noMore = false
      }

      try {
        const res = await uni.request({
          url: API_BASE,
          method: 'GET',
          data: {
            type: this.getJuheType(this.currentCategory),
            page: this.page,
            page_size: this.pageSize,
            key: API_KEY
          }
        })

        const response = Array.isArray(res) ? res[1] : res
        const responseData = response.data || response
        const articles = responseData.result?.data || responseData.data || []

        const newsData = articles.map(item => ({
          title: item.title || '无标题',
          description: item.abstract || item.title || '暂无摘要',
          url: item.url || '',
          urlToImage: item.thumbnail_pic_s || item.thumbnail_pic_s02 || item.thumbnail_pic_s03 || '',
          publishedAt: item.date || new Date().toISOString(),
          source: { name: item.author_name || item.media_name || '未知来源' },
          author: item.author_name || ''
        }))

        if (isRefresh) {
          this.newsList = newsData
        } else {
          this.newsList = [...this.newsList, ...newsData]
        }

        if (newsData.length < this.pageSize) {
          this.noMore = true
        }
      } catch (e) {
        console.error('API 调用失败:', e)
        uni.showToast({ title: '加载失败，使用演示数据', icon: 'none' })
        const mockData = this.getMockData()
        if (isRefresh) {
          this.newsList = mockData
        } else {
          this.newsList = [...this.newsList, ...mockData]
        }
      } finally {
        this.loading = false
        this.refreshing = false
      }
    },

    // 模拟数据（API 失败时备用）
    getMockData() {
      const titles = [
        '人工智能技术突破性进展，新型算法大幅提升效率',
        '全球气候变化会议达成新共识，各国承诺减排目标',
        '新能源汽车销量创新高，市场占有率持续攀升',
        'SpaceX 成功发射新一代通信卫星',
        '科学家发现新型抗癌药物，临床试验效果显著',
        '数字货币市场波动加剧，投资者需谨慎',
        '5G 网络覆盖范围扩大，偏远地区也能高速上网',
        '量子计算机取得重大突破，计算速度提升千倍'
      ]

      const sources = ['科技日报', '环球时报', '新华社', 'BBC', 'CNN', '路透社']

      const descriptions = [
        '人工智能技术取得重大突破，新型深度学习算法在图像识别领域准确率达到99.5%，为自动驾驶和医疗诊断带来新可能。',
        '联合国气候变化大会在巴黎召开，190个国家和地区代表就2030年碳排放目标达成共识，承诺加大可再生能源投资。',
        '新能源汽车市场持续火热，今年前三季度销量同比增长45%，充电桩基础设施建设同步提速。',
        'SpaceX 星链计划再进一步，成功部署第50批卫星，全球互联网覆盖范围持续扩大。',
        '医学研究团队发现新型靶向药物，在晚期癌症治疗临床试验中显示出显著疗效，患者生存期平均延长6个月。',
        '全球数字货币市场监管趋严，多国央行加快数字货币研发进度，传统金融机构积极布局。',
        '5G网络建设进入快车道，预计年底覆盖全国所有地级市，下载速度较4G提升10倍以上。',
        '量子计算领域迎来里程碑，中国科学家成功实现512量子比特纠缠，计算能力实现指数级提升。'
      ]

      return Array.from({ length: this.pageSize }, (_, i) => {
        const idx = Math.floor(Math.random() * titles.length)
        return {
          title: titles[idx],
          description: descriptions[idx],
          url: 'https://news.sina.com.cn/',
          urlToImage: i % 3 === 0 ? '' : 'https://picsum.photos/400/300?random=' + (this.page * 10 + i),
          publishedAt: new Date(Date.now() - Math.random() * 86400000 * 7).toISOString(),
          source: { name: sources[Math.floor(Math.random() * sources.length)] },
          author: '记者' + i
        }
      })
    },

    // 分类映射（聚合数据类型）
    getJuheType(category) {
      const map = {
        'general': 'top',      // 头条
        'technology': 'keji',  // 科技
        'business': 'caijing', // 财经
        'sports': 'tiyu',      // 体育
        'entertainment': 'yule', // 娱乐
        'health': 'jiankang',  // 健康（聚合数据没有，用头条代替）
        'science': 'keji'      // 科学（聚合数据没有，用科技代替）
      }
      return map[category] || 'top'
    },

    // 切换分类
    switchCategory(key) {
      if (this.currentCategory === key) return
      this.currentCategory = key
      this.fetchNews(true)
    },

    // 下拉刷新
    onRefresh() {
      this.refreshing = true
      this.fetchNews(true)
    },

    // 加载更多
    loadMore() {
      if (this.noMore || this.loading) return
      this.page++
      this.fetchNews()
    },

    // 跳转详情
    goDetail(item) {
      const data = encodeURIComponent(JSON.stringify(item))
      uni.navigateTo({
        url: `/pages/detail/detail?data=${data}`
      })
    },

    // 跳转搜索
    goSearch() {
      uni.navigateTo({ url: '/pages/search/search' })
    },

    // 加载收藏
    loadFavorites() {
      try {
        const favs = uni.getStorageSync('favorites')
        this.favorites = favs ? JSON.parse(favs) : []
      } catch (e) {
        this.favorites = []
      }
    },

    // 是否已收藏
    isFavorited(item) {
      return this.favorites.some(f => f.title === item.title)
    },

    // 切换收藏
    toggleFavorite(item) {
      const index = this.favorites.findIndex(f => f.title === item.title)
      if (index > -1) {
        this.favorites.splice(index, 1)
        uni.showToast({ title: '已取消收藏', icon: 'none' })
      } else {
        this.favorites.push(item)
        uni.showToast({ title: '已收藏', icon: 'success' })
      }
      uni.setStorageSync('favorites', JSON.stringify(this.favorites))
    },

    // 格式化时间
    formatTime(timeStr) {
      if (!timeStr) return ''
      // 聚合数据格式: "2026-04-25 10:30:00"
      const date = new Date(timeStr.replace(/-/g, '/'))
      if (isNaN(date.getTime())) return timeStr

      const now = new Date()
      const diff = now - date

      if (diff < 3600000) {
        return Math.floor(diff / 60000) + '分钟前'
      } else if (diff < 86400000) {
        return Math.floor(diff / 3600000) + '小时前'
      } else {
        return (date.getMonth() + 1) + '/' + date.getDate()
      }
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

.search-bar {
  padding: 20rpx 30rpx;
  background: #E53935;
}

.search-input {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 40rpx;
  padding: 16rpx 30rpx;
  display: flex;
  align-items: center;
}

.search-icon {
  font-size: 28rpx;
  margin-right: 10rpx;
}

.search-placeholder {
  color: #999;
  font-size: 28rpx;
}

.category-scroll {
  white-space: nowrap;
  background: #fff;
  border-bottom: 1rpx solid #eee;
}

.category-item {
  display: inline-block;
  padding: 24rpx 30rpx;
  font-size: 28rpx;
  color: #666;
  position: relative;
}

.category-item.active {
  color: #E53935;
  font-weight: bold;
}

.category-item.active::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 30rpx;
  right: 30rpx;
  height: 4rpx;
  background: #E53935;
  border-radius: 2rpx;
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

.fav-btn {
  padding: 10rpx;
  margin-left: 10rpx;
}

.fav-normal {
  font-size: 40rpx;
  color: #ccc;
}

.fav-active {
  font-size: 40rpx;
  color: #FFD700;
}

.load-more {
  text-align: center;
  padding: 30rpx;
  color: #999;
  font-size: 26rpx;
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
