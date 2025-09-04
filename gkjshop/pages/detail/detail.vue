<template>
	<view>
		详情
		<view>商品的名称：{{ info.store_name }}</view>
		<view>商品的图片： <image :src="info.image" mode=""></image>
		</view>

		<!-- 底部的导航 -->
		<view class="footer-fixed">
			<view class="left">
				<view class="item">
					<u-icon name="home" size="24"></u-icon>
					<text>首页</text>
				</view>
				<view class="item">
					<u-icon name="heart" size="24"></u-icon>
					<text>收藏</text>
				</view>
				<view class="item" @click="goCart">
					<u-icon name="shopping-cart" size="24"></u-icon>
					<text>购物车</text>
					<view class="badge">
						{{ cartCount }}
					</view>
				</view>

			</view>
			<view class="right">
				<view class="btn add-cart" @click="addCart">
					加入购物车
				</view>
				<view class="btn buy-now" @click="buyNow">
					立即购买
				</view>
			</view>
		</view>

		<u-popup closeable :round="10" :show="show" @close="close">

			<scroll-view scroll-y="true">
				<view class="sku-container">
					<view class="goods-info">
						<view class="item">
							<view class="left">
								<view class="avatar">
									<image :src="userSelectedGood.image" mode="widthFix"></image>
								</view>

							</view>
							<view class="right">
								<view class="title line2">
									{{ info.store_name }}
								</view>
								<view class="price_stock">
									<view class="price">¥ {{ userSelectedGood.price }}</view>
									<view class="stock">库存 {{ userSelectedGood.stock }}</view>
								</view>
							</view>

						</view>
					</view>
					<view class="sku_list">
						<view class="sku_item" v-for="ele in productAttr">
							<view class="attr_name">{{ ele.attr_name }}</view>
							<view class="attr_list">

								<view class="attr_item" :class=" {active:  sx.check } "
									@click="attrHandler(sx, ele.attr_value)" v-for="sx in ele.attr_value">
									{{ sx.attr }}
								</view>

							</view>
						</view>
					</view>
					<view class="step_container">
						<view class="title">
							数量
						</view>
						<view class="step">
							<u-number-box v-model="count" />
						</view>
					</view>
				</view>
			</scroll-view>

		</u-popup>


	</view>
</template>

<script>
	// 稍后要调用详情接口
	// 思考？我们要调用哪个商品的详情？在跳转之前传递商品的主键ID即可
	// 详情页要获取到传递的主键ID，如何获取？
	export default {
		data() {
			return {
				id: -1,
				info: {},
				productAttr: [],
				productValue: [],
				show: false,
				count: 1,
				cartCount: 0,

			};
		},
		onLoad(options) {
			console.log('op', options);
			this.id = options.id;
			this.getGoodsInfoById();
			this.getCartCountApi();

		},
		computed: {
			userSelectedAttrs() {
				return this.productAttr.map(v => {
					// 代表用户选中的属性
					return v.attr_value.find(item => item.check);
				});

			},
			userSelectedGood() {
				// 有的商品是没有 sku 则展示商品默认的基本信息
				if( this.userSelectedAttrs.length <= 0 ){
					return this.info;
				}
				
				// 用户选中的商品依赖用户选择的属性的组合（1. 先要拿到用户选中的属性）
				let key = this.userSelectedAttrs.map(v => v.attr).join(','); // 深空灰,新款八核M1芯片8G 256G
				return this.productValue[key];

			}
		},
		methods: {
			goCart(){
				uni.switchTab({
					url: '/pages/cart/cart'
				})
			},
			getCartCountApi() {
				uni.request({
					url: 'http://106.52.75.114/api/cart/count?numType=0',
					method: 'GET',
					// 对于需要登录后才可以访问的接口，我们在调用的时候，需要把服务器办法的凭证 token 传递过去
					header: {
						'Authori-zation': 'Bearer ' +  uni.getStorageSync('token'),
					},
					success: (res) => {
						console.log('res 购物车数量', res);
						this.cartCount = res.data.data.count;
					}
				})

			},
			attrHandler(currentSx, allAttr) {
				// 排它的思想，也就是当前项目的全部都不高亮，然后在当前项高亮
				allAttr.map(v => {
					v.check = false;
				})
				currentSx.check = true;
			},
			close() {
				this.show = false
			},
			addCart() {
				// let token = localStorage.getItem('token'); // api 浏览器用
				let token = uni.getStorageSync('token'); // 可以根据平台来自动使用对应的 api 
				// wx.getStorageSync()
				
				
				// 如果用户没有登录，则前往登录页面
				if (!token) {
					uni.navigateTo({
						url: '/pages/login/login'
					});
					return;
				}

				if (this.show) {
					console.log('this.userSelectedGood', this.userSelectedGood);
					if (!this.userSelectedGood.stock) {
						uni.showToast({
							title: '暂无商品可售',
							icon: 'none'
						});
						this.show = false;
						return;
					}

					let uniqueId = this.userSelectedGood.unique;
					uni.request({
						url: 'http://106.52.75.114/api/cart/add',
						method: 'POST',
						// 对于需要登录后才可以访问的接口，我们在调用的时候，需要把服务器办法的凭证 token 传递过去
						header: {
							'Authori-zation': 'Bearer ' + uni.getStorageSync('token'),
						},
						data: {
							"productId": this.id,
							"cartNum": this.count,
							"new": 0,
							"uniqueId": uniqueId, // 属性唯一值 我们需要把用户选择的属性的 unique 值获取到，该值是依赖于用户的点击来动态计算的，则我们考虑使用  vue 计算属性属性实现
							"virtual_type": 0
						},
						success: (res) => {
							console.log('res 加入购物车', res);
							this.getCartCountApi();
						}
					})
				}

				this.show = !this.show;
				// 代表用户登录过
				// console.log('登录存在');
			},
			buyNow() {
				let token = uni.getStorageSync('token');
				// 如果用户没有登录，则前往登录页面
				if (!token) {
					uni.navigateTo({
						url: '/pages/login/login'
					});
					return;
				}

				this.show = true;

				// 代表用户登录过
				console.log('登录存在');
			},
			getGoodsInfoById() {
				uni.request({
					url: 'http://106.52.75.114/api/product/detail/' + this.id,
					success: (res) => {
						console.log('res 商品的详情 ', res);
						this.info = res.data.data.storeInfo;
						this.productValue = res.data.data.productValue; // 不同属性构成的商品的sku信息

						// 3. 默认商品的第一个属性值应该高亮
						const allAttr = res.data.data.productAttr;
						allAttr.map(v => {
							v.attr_value[0].check = true;
						})
						this.productAttr = allAttr;
					}
				})

			}
		}
	}
</script>

<style lang="less">
	.pop-cnt {
		height: 300rpx;
	}

	.sku-container {
		height: 800rpx;
		padding: 20rpx;

		.goods-info {
			.item {
				display: flex;

				>.left {
					margin-right: 30rpx;

					.avatar {
						image {
							width: 160rpx;
							height: 160rpx;
						}
					}
				}

				>.right {
					padding: 0 40rpx;
					padding-left: 20rpx;

					>.title {

						font-size: 32rpx;
						color: #202020;
						margin-bottom: 28rpx;

					}

					>.price_stock {
						.price {
							font-size: 36rpx;
							color: #fd502f;
							margin-bottom: 4rpx;
						}

						.stock {
							font-size: 24rpx;
							color: #999;
						}
					}

				}
			}
		}

		.sku_list {
			margin: 10rpx 0;

			.sku_item {
				margin: 10rpx 0;

				.attr_name {
					font-size: 30rpx;
					color: #999;
					padding: 10rpx 0;
				}

				.attr_list {
					.attr_item {
						display: inline-block;
						border: 2rpx solid #f2f2f2;
						font-size: 26rpx;
						color: #282828;
						padding: 6rpx 32rpx;
						border-radius: 24rpx;
						margin: 20rpx 0 0 14rpx;
						background-color: #f2f2f2;

						&.active {
							background-color: #e6f3fe;
							color: #1db0fc;
							border-color: #1db0fc;
						}

					}
				}
			}
		}

		.step_container {
			margin: 20rpx 0;
			display: flex;
			justify-content: space-between;
			align-items: center;
			padding-bottom: 120rpx;

			>.title {
				font-size: 30rpx;
				color: #999;

			}

			.step {}
		}
	}

	.footer-fixed {
		position: fixed;
		z-index: 99999;
		left: 0;
		bottom: 0;
		background-color: #fff;

		padding: 0 10rpx;
		box-sizing: border-box;

		width: 750rpx;
		height: 100rpx;

		display: flex;
		justify-content: space-between;
		align-items: center;

		.left {
			display: flex;

			.item {
				margin: 0 8rpx;
				display: flex;
				flex-direction: column;
				align-items: center;
				font-size: 24rpx;

				position: relative;

				.badge {
					position: absolute;
					right: -8rpx;
					top: -8rpx;
					width: 40rpx;
					height: 40rpx;
					line-height: 40rpx;
					text-align: center;
					border-radius: 50%;

					color: #fff;
					background-color: #1db0fc;
				}

			}

		}

		.right {
			display: flex;
			align-items: center;

			.btn {
				width: 220rpx;
				height: 78rpx;
				line-height: 78rpx;
				text-align: center;
				color: #fff;
				font-size: 24rpx;
			}

			.add-cart {
				background: #22CAFD;
				border-radius: 39rpx 0 0 39rpx;
			}

			.buy-now {
				background-color: #1db0fc;
				border-radius: 0 39rpx 39rpx 0;
			}
		}
	}
</style>