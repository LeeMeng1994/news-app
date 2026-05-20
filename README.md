# 新闻聚合应用

uni-app 开发的新闻阅读应用，支持分类浏览、收藏、搜索。

## 功能
- 新闻分类：综合、科技、财经、体育、娱乐、健康、科学
- 下拉刷新、上拉加载更多
- 收藏功能（本地存储）
- 搜索 + 历史记录
- 新闻详情 WebView 浏览

## 使用真实 API
当前使用模拟数据，接入真实新闻 API 步骤：

1. 注册 [NewsAPI](https://newsapi.org) 获取免费 API Key
2. 修改 `pages/index/index.vue` 中的 `API_KEY`
3. 替换 `fetchNews` 方法中的模拟数据为真实 API 调用：

```javascript
const res = await uni.request({
  url: `${API_BASE}/top-headlines`,
  data: {
    category: this.currentCategory,
    page: this.page,
    pageSize: this.pageSize,
    apiKey: API_KEY
  }
})
this.newsList = isRefresh ? res.data.articles : [...this.newsList, ...res.data.articles]
```

## 运行
用 HBuilderX 打开项目，选择运行到浏览器或模拟器。

## 打包 APK
HBuilderX → 发行 → 原生 App-云打包 → 选择 Android → 打包。
