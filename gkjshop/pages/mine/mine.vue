<template>
  <view class="wrap">
    <!-- 用户信息区域 -->
    <view class="user-info" @click="checkLogin">
      <view class="avatar">
        <image v-if="isLogin" :src="userInfo.avatar || defaultAvatar" mode="aspectFill"></image>
        <image v-else :src="defaultAvatar" mode="aspectFill"></image>
      </view>
      <view class="info">
        <text v-if="isLogin" class="name">{{userInfo.nickname || userInfo.account}}</text>
        <text v-else class="name">未登录</text>
        <text v-if="isLogin" class="desc">账号: {{userInfo.account}}</text>
        <text v-else class="desc">点击登录账号</text>
      </view>
      <view class="arrow">
        <u-icon name="arrow-right" size="20"></u-icon>
      </view>
    </view>

    <!-- 订单状态 -->
    <view class="order-status">
      <view class="header">
        <text class="title">我的订单</text>
        <text class="more" @click="navigateTo('/pages/order/order')">全部订单 ></text>
      </view>
      <view class="status-list">
        <view class="item" @click="navigateTo('/pages/order/order?status=0')">
          <u-icon name="clock" size="28"></u-icon>
          <text>待付款</text>
        </view>
        <view class="item" @click="navigateTo('/pages/order/order?status=1')">
          <u-icon name="car" size="28"></u-icon>
          <text>待发货</text>
        </view>
        <view class="item" @click="navigateTo('/pages/order/order?status=2')">
          <u-icon name="shopping-cart" size="28"></u-icon>
          <text>待收货</text>
        </view>
        <view class="item" @click="navigateTo('/pages/order/order?status=3')">
          <u-icon name="star" size="28"></u-icon>
          <text>待评价</text>
        </view>
        <view class="item" @click="navigateTo('/pages/order/order?status=4')">
          <u-icon name="reload" size="28"></u-icon>
          <text>退款/售后</text>
        </view>
      </view>
    </view>

    <!-- 功能列表 -->
    <view class="function-list">
      <view class="item" @click="navigateTo('/pages/cart/cart')">
        <view class="left">
          <u-icon name="shopping-cart" size="24"></u-icon>
          <text>购物车</text>
        </view>
        <view class="right">
          <text class="badge" v-if="cartCount > 0">{{cartCount}}</text>
          <u-icon name="arrow-right" size="16"></u-icon>
        </view>
      </view>
      <view class="item" @click="navigateTo('/pages/collect/collect')">
        <view class="left">
          <u-icon name="heart" size="24"></u-icon>
          <text>我的收藏</text>
        </view>
        <view class="right">
          <u-icon name="arrow-right" size="16"></u-icon>
        </view>
      </view>
      <view class="item" @click="navigateTo('/pages/address/address')">
        <view class="left">
          <u-icon name="map" size="24"></u-icon>
          <text>收货地址</text>
        </view>
        <view class="right">
          <u-icon name="arrow-right" size="16"></u-icon>
        </view>
      </view>
    </view>

    <!-- 退出登录按钮 -->
    <view class="logout-btn" v-if="isLogin" @click="logout">
      <text>退出登录</text>
    </view>
  </view>
</template>

<script>
  export default {
    data() {
      return {
        isLogin: false,
        userInfo: {},
        cartCount: 0,
        defaultAvatar: 'http://106.52.75.114/uploads/attach/2023/02/20230208/75b99af6953cb55b97ffb22c922b273e.png'
      }
    },
    onShow() {
      this.checkLoginStatus();
      this.getCartCount();
    },
    methods: {
      // 检查登录状态
      checkLoginStatus() {
        const token = uni.getStorageSync('token');
        if (token) {
          this.getUserInfo();
          this.isLogin = true;
        } else {
          this.isLogin = false;
          this.userInfo = {};
        }
      },
      
      // 获取用户信息
      getUserInfo() {
        uni.request({
          url: 'http://106.52.75.114/api/user',
          method: 'GET',
          header: {
            'Authori-zation': 'Bearer ' + uni.getStorageSync('token'),
          },
          success: (res) => {
            if (res.data.status === 200) {
              this.userInfo = res.data.data;
            } else {
              uni.showToast({
                title: '获取用户信息失败',
                icon: 'none'
              });
            }
          }
        })
      },
      
      // 获取购物车数量
      getCartCount() {
        uni.request({
          url: 'http://106.52.75.114/api/cart/count?numType=0',
          method: 'GET',
          header: {
            'Authori-zation': 'Bearer ' + uni.getStorageSync('token'),
          },
          success: (res) => {
            if (res.data.status === 200) {
              this.cartCount = res.data.data.count;
            }
          }
        })
      },
      
      // 检查登录状态并跳转
      checkLogin() {
        if (!this.isLogin) {
          uni.navigateTo({
            url: '/pages/login/login'
          });
        }
      },
      
      // 导航到指定页面
      navigateTo(url) {
        if (!this.isLogin && url !== '/pages/cart/cart') {
          uni.navigateTo({
            url: '/pages/login/login'
          });
          return;
        }
        uni.navigateTo({
          url: url
        });
      },
      
      // 退出登录
      logout() {
        uni.showModal({
          title: '提示',
          content: '确定要退出登录吗？',
          success: (res) => {
            if (res.confirm) {
              uni.removeStorageSync('token');
              this.isLogin = false;
              this.userInfo = {};
              this.cartCount = 0;
              uni.showToast({
                title: '已退出登录',
                icon: 'success'
              });
            }
          }
        });
      }
    }
  }
</script>

<style lang="less" scoped>
  .wrap {
    padding: 20rpx 30rpx;
    background-color: #f7f7f7;
    min-height: 100vh;
    
    .user-info {
      display: flex;
      align-items: center;
      padding: 30rpx;
      background-color: #fff;
      border-radius: 16rpx;
      margin-bottom: 20rpx;
      
      .avatar {
        width: 120rpx;
        height: 120rpx;
        border-radius: 50%;
        overflow: hidden;
        margin-right: 30rpx;
        
        image {
          width: 100%;
          height: 100%;
        }
      }
      
      .info {
        flex: 1;
        display: flex;
        flex-direction: column;
        
        .name {
          font-size: 32rpx;
          font-weight: bold;
          color: #333;
          margin-bottom: 10rpx;
        }
        
        .desc {
          font-size: 24rpx;
          color: #999;
        }
      }
      
      .arrow {
        color: #999;
      }
    }
    
    .order-status {
      background-color: #fff;
      border-radius: 16rpx;
      padding: 20rpx;
      margin-bottom: 20rpx;
      
      .header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding-bottom: 20rpx;
        border-bottom: 1rpx solid #f5f5f5;
        
        .title {
          font-size: 28rpx;
          font-weight: bold;
          color: #333;
        }
        
        .more {
          font-size: 24rpx;
          color: #999;
        }
      }
      
      .status-list {
        display: flex;
        justify-content: space-between;
        padding-top: 30rpx;
        
        .item {
          display: flex;
          flex-direction: column;
          align-items: center;
          
          text {
            font-size: 24rpx;
            color: #666;
            margin-top: 10rpx;
          }
        }
      }
    }
    
    .function-list {
      background-color: #fff;
      border-radius: 16rpx;
      padding: 0 20rpx;
      
      .item {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 30rpx 0;
        border-bottom: 1rpx solid #f5f5f5;
        
        &:last-child {
          border-bottom: none;
        }
        
        .left {
          display: flex;
          align-items: center;
          
          text {
            font-size: 28rpx;
            color: #333;
            margin-left: 20rpx;
          }
        }
        
        .right {
          display: flex;
          align-items: center;
          
          .badge {
            background-color: #f30a20;
            color: #fff;
            font-size: 20rpx;
            padding: 0 10rpx;
            border-radius: 20rpx;
            margin-right: 20rpx;
          }
        }
      }
    }
    
    .logout-btn {
      margin-top: 40rpx;
      background-color: #fff;
      color: #f30a20;
      text-align: center;
      padding: 25rpx 0;
      border-radius: 16rpx;
      font-size: 28rpx;
    }
  }
</style>