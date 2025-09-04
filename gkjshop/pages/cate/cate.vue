<template>
  <view class="sub-category-page">
    <!-- 搜索框 -->
    <view class="search-bar">
      <view class="search-input" @click="goSearch">
        <u-icon name="search" size="18" color="#999"></u-icon>
        <text class="placeholder">搜索商品</text>
      </view>
    </view>

    <!-- 分类banner -->
    <image 
      class="category-banner" 
      :src="categoryInfo.pic" 
      mode="widthFix"
      v-if="categoryInfo.pic"
    ></image>

    <!-- 筛选栏 -->
    <view class="filter-bar">
      <view 
        class="filter-item" 
        :class="{active: sortType === 1}"
        @click="changeSort(1)"
      >
        <text>综合</text>
      </view>
      <view 
        class="filter-item" 
        :class="{active: sortType === 2}"
        @click="changeSort(2)"
      >
        <text>销量</text>
        <u-icon 
          :name="salesOrder === 'desc' ? 'arrow-up' : 'arrow-down'" 
          size="12" 
          color="#999"
        ></u-icon>
      </view>
      <view 
        class="filter-item" 
        :class="{active: sortType === 3}"
        @click="changeSort(3)"
      >
        <text>价格</text>
        <u-icon 
          :name="priceOrder === 'desc' ? 'arrow-up' : 'arrow-down'" 
          size="12" 
          color="#999"
        ></u-icon>
      </view>
    </view>

    <!-- 商品列表 -->
    <view class="goods-list">
      <view 
        class="goods-item" 
        v-for="goods in goodsList" 
        :key="goods.id"
        @click="goDetail(goods.id)"
      >
        <image class="goods-image" :src="goods.image" mode="aspectFill"></image>
        <view class="goods-info">
          <text class="goods-name line2">{{goods.store_name}}</text>
          <view class="goods-price">
            <text class="current-price">¥{{goods.price}}</text>
            <text class="original-price" v-if="goods.ot_price">¥{{goods.ot_price}}</text>
          </view>
          <view class="sales">已售 {{goods.sales}}</view>
        </view>
      </view>
    </view>

    <!-- 加载更多 -->
    <view class="load-more" v-if="loading">
      <u-loading-icon></u-loading-icon>
      <text>加载中...</text>
    </view>
    <view class="no-more" v-if="noMore">没有更多了~</view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      categoryId: -1,
      categoryInfo: {}, // 分类信息
      goodsList: [], // 商品列表
      page: 1, // 当前页码
      limit: 10, // 每页数量
      loading: false, // 是否正在加载
      noMore: false, // 是否没有更多数据
      sortType: 1, // 排序类型 1:综合 2:销量 3:价格
      salesOrder: 'desc', // 销量排序 desc:降序 asc:升序
      priceOrder: 'desc' // 价格排序 desc:降序 asc:升序
    }
  },
  onLoad(options) {
    this.categoryId = options.id
    this.getCategoryInfo()
    this.getGoodsList()
  },
  methods: {
    // 获取分类信息
    getCategoryInfo() {
      uni.request({
        url: `http://106.52.75.114/api/category/${this.categoryId}`,
        success: (res) => {
          this.categoryInfo = res.data.data || {}
        }
      })
    },
    
    // 获取商品列表
    getGoodsList() {
      if (this.loading || this.noMore) return
      
      this.loading = true
      
      let url = `http://106.52.75.114/api/products?cid=${this.categoryId}&page=${this.page}&limit=${this.limit}`
      
      // 添加排序参数
      if (this.sortType === 2) {
        url += `&salesOrder=${this.salesOrder}`
      } else if (this.sortType === 3) {
        url += `&priceOrder=${this.priceOrder}`
      }
      
      uni.request({
        url: url,
        success: (res) => {
          const newList = res.data.data || []
          if (newList.length < this.limit) {
            this.noMore = true
          }
          
          if (this.page === 1) {
            this.goodsList = newList
          } else {
            this.goodsList = [...this.goodsList, ...newList]
          }
          
          this.page++
        },
        complete: () => {
          this.loading = false
        }
      })
    },
    
    // 切换排序方式
    changeSort(type) {
      if (this.sortType === type) {
        // 如果是当前排序方式，切换升序降序
        if (type === 2) {
          this.salesOrder = this.salesOrder === 'desc' ? 'asc' : 'desc'
        } else if (type === 3) {
          this.priceOrder = this.priceOrder === 'desc' ? 'asc' : 'desc'
        }
      } else {
        this.sortType = type
      }
      
      // 重置分页数据
      this.page = 1
      this.noMore = false
      this.goodsList = []
      
      // 重新加载数据
      this.getGoodsList()
    },
    
    // 跳转到搜索页
    goSearch() {
      uni.navigateTo({
        url: '/pages/search/search'
      })
    },
    
    // 跳转到商品详情
    goDetail(id) {
      uni.navigateTo({
        url: `/pages/detail/detail?id=${id}`
      })
    },
    
    // 加载更多
    loadMore() {
      if (!this.noMore) {
        this.getGoodsList()
      }
    }
  },
  
  // 下拉刷新
  onPullDownRefresh() {
    this.page = 1
    this.noMore = false
    this.getGoodsList()
    setTimeout(() => {
      uni.stopPullDownRefresh()
    }, 1000)
  },
  
  // 上拉加载更多
  onReachBottom() {
    this.loadMore()
  }
}
</script>

<style lang="less" scoped>
.sub-category-page {
  padding-bottom: 100rpx;
  background-color: #f7f7f7;
  
  .search-bar {
    padding: 15rpx 30rpx;
    background-color: #fff;
    
    .search-input {
      height: 70rpx;
      background-color: #f5f5f5;
      border-radius: 35rpx;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #999;
      font-size: 28rpx;
      
      .placeholder {
        margin-left: 10rpx;
      }
    }
  }
  
  .category-banner {
    width: 100%;
    height: 200rpx;
  }
  
  .filter-bar {
    display: flex;
    height: 80rpx;
    background-color: #fff;
    margin-bottom: 20rpx;
    
    .filter-item {
      flex: 1;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 28rpx;
      color: #666;
      
      &.active {
        color: #92CF38;
        font-weight: bold;
      }
      
      u-icon {
        margin-left: 5rpx;
      }
    }
  }
  
  .goods-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    padding: 0 20rpx;
    
    .goods-item {
      width: 48%;
      margin-bottom: 20rpx;
      background-color: #fff;
      border-radius: 10rpx;
      overflow: hidden;
      
      .goods-image {
        width: 100%;
        height: 320rpx;
      }
      
      .goods-info {
        padding: 15rpx;
        
        .goods-name {
          font-size: 26rpx;
          color: #333;
          line-height: 1.4;
        }
        
        .goods-price {
          margin-top: 10rpx;
          display: flex;
          align-items: center;
          
          .current-price {
            font-size: 28rpx;
            color: #FF3A3A;
            font-weight: bold;
          }
          
          .original-price {
            font-size: 22rpx;
            color: #999;
            text-decoration: line-through;
            margin-left: 10rpx;
          }
        }
        
        .sales {
          font-size: 22rpx;
          color: #999;
          margin-top: 5rpx;
        }
      }
    }
  }
  
  .load-more, .no-more {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 80rpx;
    font-size: 24rpx;
    color: #999;
  }
}
</style>