<template>
	<view class="wrap">
		<view class="header">
			<view class="left">
				<view>购物车数量 <text class="number">12</text></view>
			</view>
			<view class="op" @click="switchManagerHandler">
				<image src='http://106.52.75.114/uploads/attach/2023/06/20230615/156201b67aecbd6af2dd7932facd55ef.png'
					class="icon"></image>
				<text>管理</text>
			</view>
		</view>
		<scroll-view class="list-container" scroll-y="true">
			<view class="list">

				<u-empty v-if="list.length == 0" mode="car" icon="http://cdn.uviewui.com/uview/empty/car.png">
				</u-empty>

				<view v-else class="item" v-for="(item, index) in cartList" :key="index">
					<view class="left" @click="checkHandler(item)">
						<!-- 选中 -->
						<image mode="widthFix"
							src='http://106.52.75.114/uploads/attach/2023/06/20230615/f590013285b1f93bbc0cab67045debc1.png'
							v-if="item.checked" />

						<!-- 未选中 -->
						<image
							src="http://106.52.75.114/uploads/attach/2023/06/20230615/e41e51a4b66dbebb256179998f580d2c.png"
							mode="widthFix" v-else />

					</view>
					<view class="middle">
						<image :src="item.productInfo.image" class="cover"></image>
						<view class="info">
							<view class="title">{{ item.productInfo.store_name }}</view>
							<view class="attr">
								属性：{{ item.productInfo && item.productInfo.attrInfo && item.productInfo.attrInfo.suk }}
							</view>
							<view class="price">￥ {{ item.productInfo.price }}</view>
						</view>
					</view>
					<view class="right">
						<image
							src="http://106.52.75.114/uploads/attach/2023/06/20230615/b8b35ac767920bcc6d98169ca2b20cd2.png"
							class="sub" @click="op('sub', item)"></image>
						<text class="number">{{ item.cart_num }}</text>
						<image
							src="http://106.52.75.114/uploads/attach/2023/06/20230615/d48bbf2c3f1710033262c34894e2d979.png"
							class="add" @click="op('add', item)"></image>
					</view>
				</view>
			</view>
		</scroll-view>

		<view class="footer">
			<view class="left">
				<view class="check" @click="allCheckHandler">
					<image class="icon" v-if="allCheck"
						src='http://106.52.75.114/uploads/attach/2023/06/20230615/f590013285b1f93bbc0cab67045debc1.png' />
					<image class="icon" v-else
						src='http://106.52.75.114/uploads/attach/2023/06/20230615/e41e51a4b66dbebb256179998f580d2c.png' />
					<text class="number">全选({{ hasCheckedTotal }})</text>
				</view>
				<view class="total" v-show="switchManager == 0">
					<text class="n">￥ {{ totalPrice }}</text>
				</view>
			</view>
			<view class="right" v-if="switchManager == 0">去结算</view>
			<view class="right del-collect" v-else>
				<u-button type="primary" :plain="true" :hairline="true" text="收藏" size="small">
				</u-button>
				<u-button type="error" :plain="true" :hairline="true" text="删除" size="small">
				</u-button>
			</view>

		</view>

	</view>
</template>

<script>
	export default {
		data() {
			return {
				list: [{}],
				switchManager: 0,
				cartList: [],
				allCheckStatus: false,

			}
		},
		created() {
			this.getCartListApi();
		},
		computed: {
			totalPrice() {
				return this.cartList.reduce((prev, item) => {
					return prev + item.truePrice * item.cart_num;
				}, 0)
			},
			allCheck() {
				return this.cartList.every(v => v.checked);
			},
			hasCheckedTotal() {
				return this.cartList.filter(v => v.checked).length;
			}
		},
		methods: {
			allCheckHandler() {
				this.allCheckStatus = !this.allCheckStatus;

				if (this.allCheckStatus) {
					this.cartList.map(v => {
						v.checked = true;
					})
				} else {
					this.cartList.map(v => {
						v.checked = false;
					})
				}

			},
			checkHandler(item) {
				item.checked = !item.checked;
			},

			op(type, item) {
				console.log('type item', type, item);

				if (type == 'add') {
					if (item.cart_num >= 99) {
						uni.showToast({
							title: '最大购买数量为 99 件',
							icon: 'none'
						});
					} else {
						item.cart_num++
					}

				} else {
					if (item.cart_num <= 1) {
						uni.showToast({
							title: '最少购买 1件',
							icon: 'none'
						})
					} else {
						item.cart_num--
					}
				}

				uni.request({
					url: 'http://106.52.75.114/api/cart/num',
					method: 'POST',
					header: {
						'Authori-zation': 'Bearer ' + uni.getStorageSync('token'),
					},
					data: {
						"id": item.id,
						"number": item.cart_num,
					},
					success: (res) => {
						console.log('修改', res);
					}
				})
			},
			switchManagerHandler() {
				this.switchManager = this.switchManager == 1 ? 0 : 1;
			},
			getCartListApi() {
				uni.request({
					url: 'http://106.52.75.114/api/cart/list?numType=0',
					method: 'GET',
					header: {
						'Authori-zation': 'Bearer ' + uni.getStorageSync('token'),
					},
					success: (res) => {
						console.log('res 购物车列表', res);
						// 由于页面上需要标识这个商品是否被选中，则我们需要额外的给该商品增加一个字段 checked 
						const cartList = res.data.data.valid;

						cartList.map(v => {
							v.checked = false;
						})

						this.cartList = cartList;
					}
				})
			}
		}
	}
</script>

<style lang="less">
	page {
		width: 100%;
		height: 100%;
	}

	// /deep/
	.evan-checkbox__label {
		color: #fff !important;
	}

	.totalCartCount {
		color: #fff !important;
		font-size: 28rpx;
	}

	.wrap {
		width: 100%;
		height: 100%;

		display: flex;
		flex-direction: column;
		justify-content: space-between;


		.header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			border-bottom: 1rpx solid #BBBFCD;
			padding: 22rpx 34rpx;
			height: 84rpx;

			.left {
				font-size: 28rpx;

				>view {
					font-weight: 700;
					color: #151F38;
				}

				.number {
					color: #F30A20;
					margin-left: 6rpx;

				}
			}

			.op {
				display: flex;
				align-items: center;

				.icon {
					width: 24rpx;
					height: 25rpx;
					margin-right: 8rpx;
				}

				text {
					font-size: 24rpx;
					color: #697080;

				}
			}
		}

		.list-container {
			height: calc(100vh - 84rpx - 94rpx - 180rpx);
		}

		.list {
			padding: 0 40rpx;
			margin-top: 30rpx;

			>.item {
				margin: 30rpx 0;
				display: flex;
				align-items: center;

				.left {
					margin-right: 20rpx;
					width: 34rpx;
					height: 34rpx;

					image {
						width: 100%;
						height: 100%;
					}
				}

				.middle {
					display: flex;

					width: 600rpx;
					margin-right: 40rpx;

					.cover {
						width: 150rpx;
						height: 150rpx;
						margin-right: 16rpx;
						border-radius: 10rpx;
					}

					.info {
						flex: 1;

						.title {
							font-size: 26rpx;
							font-weight: 700;
							color: #151F38;

							text-overflow: -o-ellipsis-lastline;
							overflow: hidden;
							text-overflow: ellipsis;
							display: -webkit-box;
							-webkit-line-clamp: 2;
							line-clamp: 2;
							-webkit-box-orient: vertical;


						}

						.attr {
							font-size: 24rpx;
							color: #878C9A;
							margin-top: 4rpx;
							margin-bottom: 4rpx;
							text-overflow: -o-ellipsis-lastline;
							overflow: hidden;
							text-overflow: ellipsis;
							display: -webkit-box;
							-webkit-line-clamp: 2;
							line-clamp: 1;
							-webkit-box-orient: vertical;

						}

						.price {
							font-size: 26rpx;
							color: #FF3A3A;

						}

					}

				}

				.right {
					justify-self: flex-end;
					display: flex;
					align-items: center;

					.sub,
					.add {
						width: 41rpx;
						height: 41rpx;

					}

					.number {
						margin: 0 16rpx;
						font-size: 26rpx;
						color: #0D182E;
					}

					.add {}

				}
			}
		}

		.footer {
			display: flex;
			height: 94rpx;

			>.left {
				flex: 3;
				background: #3C3C48;

				// padding: 55rpx 42rpx 18rpx 20rpx;
				box-sizing: border-box;

				display: flex;
				justify-content: space-between;
				align-items: center;
				padding-left: 55rpx;
				padding-right: 20rpx;
				padding-bottom: 20rpx;
				padding-top: 20rpx;

				.check {
					display: flex;
					align-items: center;

					.icon {
						width: 34rpx;
						height: 34rpx;
					}

					>.number {
						font-size: 24rpx;
						color: #ADADB0;
						margin-left: 14rpx;
					}
				}

				.total {
					display: flex;
					flex-direction: column;

					.n {

						font-size: 30rpx;
						color: #fff;
						margin-bottom: 4rpx;

					}

					.minus {
						font-size: 24rpx;
						color: #B4B4B7;
					}
				}

			}

			>.right {
				flex: 3;
				background: #94CF39;
				text-align: center;
				display: flex;
				justify-content: center;
				align-items: center;
				color: #fff;
				font-size: 28rpx;
			}

			>.del-collect {
				background-color: #3C3C48;
			}

		}
	}
</style>