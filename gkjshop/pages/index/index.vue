<template>
	<view class="wrap">
		<view class="header">
			<view class="search">
				新品暖心鸡汤5折半价
			</view>
			<view class="kw">
				<view class="item">
					热搜：
				</view>

				<view class="item" v-for="(item, index) in hotList" :key="index">
					{{ item }}
				</view>


			</view>

			<view class="banner">
				<image src="http://106.52.75.114/uploads/attach/2023/03/20230301/429eb154140e01ed4a40e010d705fda2.jpg"
					mode="widthFix" />
			</view>

		</view>
		<view class="jgg">
			<!-- item 代表是 navList数组里面的每一个元素，元素是一个对象，该对象存在 img title url 属性  -->
			<view class="item" v-for="(item, index) in navList" :key="index">
				<image :src="item.img" mode="widthFix" />
				<text>{{ item.title }}</text>
			</view>

		</view>
		<view class="notice">
			<view class="icon">
				<image src="http://106.52.75.114/uploads/attach/2023/06/20230614/bc5819be3c6638085e2da7a3a3c300b7.png"
					mode="widthFix" />
			</view>
			<text>周末限量优惠，周二会员日最低两折，八月惊喜不断~</text>
		</view>

		<view class="promation">
			<view class="p-top">
				<view class="left">
					<image
						src="http://106.52.75.114/uploads/attach/2023/06/20230614/6f45a5d7ae5537e5d2b7b69218f59e72.png"
						mode="widthFix" />
					<text class="title">促销精品</text>
					<text class="sub-title">诚意推荐品质商品</text>
				</view>
				<view class="right">
					<image
						src="http://106.52.75.114/uploads/attach/2023/06/20230614/d7018b03c9ef31356c0b7aeb16817f9d.png"
						mode="widthFix" />
				</view>
			</view>
			<view class="p-content">

				<view v-for='(item, index) in cxList' :key='index' class="item">
					<view class="left">
						<image :src="item.image" alt="widthFix" />
						<view class="info">
							<text>{{ item.store_name }}</text>
							<view class="price">
								<view class="num">￥{{item.price}}</view>
								<view class="num del">¥{{item.ot_price}}</view>
							</view>
						</view>
					</view>
					<view class="right" @click="goDetail(item.id)">
						抢购
					</view>
				</view>



			</view>
		</view>
		<view class="news">
			<view class="title">
				<text class="l-title">新品·首发</text>
				<text class="more">更多</text>
			</view>
			<view class="content">

				<view class="item"
				 @click="goDetail(item.id)"
				 v-for="(item, index) in newsList" :key="index">
					<view class="top">
						<image :src="item.image" alt="widthFix" />
						<view class="info">
							<text class="line2">{{ item.store_name }}</text>
							<view class="sale">月售{{ item.sales }}</view>
							<view class="price">
								<view class="num">￥{{ item.price }}</view>
								<view class="num del">¥{{ item.ot_price }}</view>
							</view>
						</view>
					</view>
				</view>

			</view>

		</view>

		<view class="signal-goods">
			<view class="p-top">
				<view class="left">
					<image
						src="http://106.52.75.114/uploads/attach/2023/06/20230614/779f1b5f67ffbb493356217b0ec834a7.png"
						mode="widthFix" />
					<text class="title">精选单品</text>
					<text class="sub-title">诚意推荐品质商品</text>
				</view>
				<view class="right">
					<image
						src="http://106.52.75.114/uploads/attach/2023/06/20230614/d7018b03c9ef31356c0b7aeb16817f9d.png"
						mode="widthFix" />
				</view>
			</view>
			<view class="p-content">

				<view class="item" 
				@click="goDetail(item.id)"
				v-for="(item, index) in dpList" :key="index">
					<view class="top">
						<image :src="item.image" alt="widthFix" />
						<view class="info">
							<text class="line2">{{ item.store_name }}</text>
							<view class="price">
								<text class="num">￥{{ item.price }}</text>

							</view>
						</view>
					</view>

				</view>

			</view>
		</view>

		<view class="category">
			<view class="tabs">

				<view class="item" :class=" currentCateId == item.id ? 'active' : '' " @click="tabHandler(item)"
					v-for="(item, index) in cateList" :key="index">{{ item.cate_name }}</view>

				<!-- active 逻辑：当用户点击哪个分类的时候，哪个分类就要高亮 -->

				<!-- <view class="item active">家用电器</view> -->
			</view>
			<view class="tab-content">

				<view class="item" 
				v-for="(item, index) in goodsList" :key="index">
					<view class="left">
						<image :src="item.image" alt="widthFix" />
						<view class="info">
							<text class="line2">{{ item.store_name }}</text>
							<view class="stock">库存：{{ item.stock }}</view>
							<view class="price">
								<view class="num">￥{{ item.price }}</view>
								<view class="num del">已售 {{ item.sales }}</view>
							</view>
						</view>
					</view>
					<view class="right" @click="goDetail(item.id)">
						抢购
					</view>
				</view>

			</view>
		</view>

	</view>
</template>
<script>
	export default {
		data() {
			return {
				hotList: [],
				navList: [],
				cxList: [],
				newsList: [],
				dpList: [],
				cateList: [],
				currentCateId: -1, // 记录当前用户点击的分类的主键ID
				goodsList: [], // 对应分类下的商品列表



			}
		},
		created() {
			this.getHotListByApi();
			this.getNavListByApi();
			this.getCuxiaoListByApi();
			this.getNewsListByApi();
			this.getJxdpByApi();
			this.getCategoryListByApi();
		},
		methods: {
			goDetail(id) {
				// 点击的时候前往详情 https://uniapp.dcloud.net.cn/api/router.html#navigateto
				uni.navigateTo({
					url: '/pages/detail/detail?id=' + id,
				})
			},
			tabHandler(item) {
				console.log('item', item);
				this.currentCateId = item.id;
				// 获取对应分类下的商品列表信息
				this.getGoodsListByCateId(item.id);
			},
			getGoodsListByCateId(cate_id) {
				uni.request({
					url: 'http://106.52.75.114/api/products?keyword&priceOrder&salesOrder&news=0&page=1&limit=10&cid=' +
						cate_id,
					success: (res) => {
						console.log('res 对应分类下的商品列表信息 ', res);
						this.goodsList = res.data.data;
					}
				})
			},
			getCategoryListByApi() {
				uni.request({
					url: 'http://106.52.75.114/api/category',
					success: (res) => {
						console.log('res 分类列表 ', res);
						this.cateList = res.data.data;
						// 1. 手工的将第一个分类设置为高亮
						let id = this.cateList[0].id;
						this.currentCateId = id;

						// 2. 获取第一个分类下的商品列表信息
						this.getGoodsListByCateId(id);
					}
				})
			},
			getJxdpByApi() {
				// 由于后端没有提供该接口，我们是使用的促销精品的第二页的数据 
				// page 是 2
				// limit 取了 4条
				uni.request({
					url: 'http://106.52.75.114/api/home/products?page=2&limit=4&type=5&newsOrder&salesOrder&selectId&selectType=0',
					success: (res) => {
						console.log('res 单品精选 ', res);
						this.dpList = res.data.data.list;
					}
				})
			},
			getNewsListByApi() {
				uni.request({
					url: 'http://106.52.75.114/api/home/products?page=1&limit=3&type=6&newsOrder&salesOrder&selectId&selectType=0',
					success: (res) => {
						console.log('res 首发新品 ', res);
						this.newsList = res.data.data.list;
					}
				})
			},
			getCuxiaoListByApi() {
				// limit 代表要返回的条数 默认是6，但是希望是 3
				uni.request({
					url: 'http://106.52.75.114/api/home/products?page=1&limit=3&type=5&newsOrder&salesOrder&selectId&selectType=0',
					success: (res) => {
						console.log('res 促销精品 ', res);
						this.cxList = res.data.data.list; // 数据的结构 也是一个对象数组 [ {}, {} ]
					}
				})
			},
			getNavListByApi() {
				uni.request({
					url: 'http://106.52.75.114/api/v2/home/navs',
					success: (res) => {
						this.navList = res.data.data.list;
						console.log('res 金刚区数据 ', this.navList);
					}

				})

			},
			getHotListByApi() {
				uni.request({
					url: 'http://106.52.75.114/api/v2/hot/keywords',
					success: (res) => {
						console.log('res', res);
						this.hotList = res.data.data.list;
					}

				})
			}
		}
	}
</script>




<style lang="less" scoped>
	

	.wrap {
		.header {
			width: 100%;
			height: 245rpx;
			background-color: #92CF38;
			padding-left: 50rpx;
			padding-right: 50rpx;
			box-sizing: border-box;
			padding-top: 10rpx;
			margin-bottom: 190rpx;

			.search {
				// border: 1px solid #000;
				height: 50rpx;
				border-radius: 25rpx;
				line-height: 50rpx;
				color: #ABB0C1;
				font-size: 24rpx;
				background-color: #fff;
				padding-left: 46rpx;
				position: relative;

				&::before {
					display: block;
					content: '';
					background-image: url(http://106.52.75.114/uploads/attach/2023/06/20230614/ff0893ed816afd1b477acbb02afc4fc7.png);
					background-repeat: no-repeat;
					background-size: 23rpx 23rpx;

					position: absolute;
					left: 15rpx;
					top: 50%;
					transform: translateY(-50%);

					width: 23rpx;
					height: 23rpx;

				}

			}

			.kw {
				padding-top: 28rpx;
				display: flex;
				color: #fff;
				font-size: 24rpx;

				.item {
					padding: 0 18rpx;
					position: relative;
					// https://www.jb51.cc/css/220426.html

					&:not(:first-child):not(:last-child) {

						&::after {
							position: absolute;
							right: 0;
							top: 50%;
							transform: translateY(-50%);
							height: 20rpx;
							content: '';
							border: 1rpx solid #fff;

						}

					}


				}
			}

			.banner {
				margin-top: 25rpx;

				image {
					width: 650rpx;
				}
			}
		}

		.jgg {
			padding: 0 50rpx;

			display: flex;
			justify-content: space-between;
			flex-wrap: wrap;

			.item {
				width: 25%;
				display: flex;
				flex-direction: column;
				justify-content: center;
				align-items: center;
				margin-bottom: 30rpx;

				image {
					width: 100rpx;
					height: 100rpx;
				}

				text {
					font-size: 24rpx;
					color: #151F38;
					margin-top: 21rpx;
				}
			}

		}

		.notice {
			display: flex;
			align-items: center;
			padding: 0 50rpx;
			margin-bottom: 48rpx;

			.icon {
				margin-right: 15rpx;

				image {
					width: 29rpx;
					height: 25rpx;
				}
			}

			text {
				font-size: 24rpx;
				color: #444A5C;
			}
		}

		.promation {
			padding: 0 50rpx;

			.p-top {
				display: flex;
				justify-content: space-between;
				align-items: center;
				margin-bottom: 30rpx;

				.left {
					display: flex;
					// align-items: flex-end;
					align-items: center;

					image {
						width: 31rpx;
					}

					.title {
						font-weight: 800;
						font-size: 30rpx;
						color: #0D182E;
						padding-left: 8rpx;
						padding-right: 12rpx;
					}

					.sub-title {
						font-size: 24rpx;
						color: #BBBFCD;
						align-self: flex-end;
					}

				}

				.right {
					image {
						width: 10rpx;
						height: 17rpx;
					}
				}
			}

			.p-content {
				.item {
					display: flex;
					justify-content: space-between;
					align-items: center;
					padding-bottom: 21rpx;
					padding-top: 21rpx;
					border-bottom: 1px solid #F0F4FB;

					.left {
						display: flex;

						image {
							width: 140rpx;
							height: 140rpx;
							margin-right: 18rpx;

						}

						.info {
							display: flex;
							flex-direction: column;
							justify-content: space-between;
							width: 306rpx;

							text {
								font-size: 26rpx;
								color: #151F38;

							}

							.price {
								display: flex;

								.num {
									font-size: 24rpx;
									color: #FF3A3A;
								}

								.del {
									font-size: 24rpx;
									color: #BCC1CA;
									text-decoration: line-through;
									margin-left: 19rpx;
								}
							}
						}

					}

					.right {
						background-color: #F83E3D;
						height: 48rpx;
						line-height: 48rpx;
						text-align: center;
						font-size: 26rpx;
						color: #fff;
						padding: 0 30rpx;
						border-radius: 24rpx;
					}

				}
			}
		}

		.news {
			padding-left: 36rpx;
			padding-right: 36rpx;
			margin-bottom: 68rpx;

			.title {
				width: 680rpx;
				height: 86rpx;

				background-image: url(http://106.52.75.114/uploads/attach/2023/06/20230614/d754f5f7c914981129f465ecbd3d8477.png);
				background-size: 680rpx 86rpx;
				background-repeat: no-repeat;

				display: flex;
				justify-content: space-between;
				align-items: center;
				padding: 0 30px;
				box-sizing: border-box;
				margin-bottom: 20rpx;

				.l-title {
					font-size: 32rpx;
					color: #FFFFFF;

				}

				.more {
					height: 46rpx;
					line-height: 46rpx;
					text-align: center;
					font-size: 24rpx;
					border-radius: 24rpx;
					padding: 2rpx 40rpx;
					background: #171D95;
					font-size: 24rpx;
					color: #fff;

				}
			}

			.content {
				display: flex;
				justify-content: space-between;

				.item {
					width: 32%;
					display: flex;
					flex-direction: column;

					.top {
						image {
							width: 216rpx;
							height: 216rpx;
						}

						.info {
							text {
								font-size: 26rpx;
								font-weight: 600;
								color: #151F38;
							}

							.sale {
								margin-top: 10rpx;
								margin-bottom: 10rpx;

								font-size: 24rpx;
								color: #878C9A;
							}

							.price {
								display: flex;

								>view.num {
									font-size: 24rpx;
									color: #FF3A3A;
									margin-right: 20rpx;
								}

								>view.del {
									font-size: 24rpx;
									color: #878C9A;
								}
							}
						}

					}

					.bottom {}
				}
			}

		}

		.signal-goods {

			padding: 0 50rpx;

			.p-top {
				display: flex;
				justify-content: space-between;
				align-items: center;
				margin-bottom: 30rpx;

				.left {
					display: flex;
					align-items: flex-end;

					image {
						width: 31rpx;
					}

					.title {
						font-weight: 800;
						font-size: 30rpx;
						color: #0D182E;
						padding-left: 4rpx;
						padding-right: 12rpx;
					}

					.sub-title {
						font-size: 24rpx;
						color: #BBBFCD;
					}

				}

				.right {
					image {
						width: 10rpx;
						height: 17rpx;
					}
				}
			}

			.p-content {
				display: flex;
				flex-wrap: wrap;
				justify-content: space-between;

				.item {
					width: 48%;
					display: flex;
					justify-content: space-between;
					padding-bottom: 21rpx;
					padding-top: 21rpx;
					border-bottom: 1px solid #F0F4FB;

					>.top {
						display: flex;
						flex-direction: column;

						image {
							width: 330rpx;
							height: 330rpx;
							margin-bottom: 17rpx;

						}

						.info {
							display: flex;
							flex-direction: column;
							justify-content: space-between;

							text {
								font-size: 26rpx;
								color: #151F38;
								margin: 10rpx 0;

							}

							.price {
								.num {
									background-color: #FFE8EE;
									font-size: 24rpx;
									color: #FF3A3A;
									padding: 4rpx;

								}


							}
						}

					}


				}
			}

		}

		.category {
			padding: 0 50rpx;
			margin-top: 20rpx;

			.tabs {
				display: flex;
				justify-content: space-between;
				margin-bottom: 20rpx;

				.item {
					font-size: 26rpx;
					color: #0E1527;

					position: relative;
					padding: 14rpx 0;


					&.active {
						font-weight: 800;
						color: #0E1527;

						&::before {
							position: absolute;
							left: 50%;
							bottom: -14rpx;
							transform: translateX(-50%);

							content: '';
							width: 40px;
							height: 4px;
							background: #94CF39;
							border-radius: 2px;
						}

					}
				}
			}

			.tab-content {
				.item {
					display: flex;
					justify-content: space-between;
					align-items: center;
					padding-bottom: 21rpx;
					padding-top: 21rpx;
					border-bottom: 1px solid #F0F4FB;

					.left {
						display: flex;

						image {
							width: 140rpx;
							height: 140rpx;
							margin-right: 18rpx;

						}

						.info {
							display: flex;
							flex-direction: column;
							justify-content: space-between;
							width: 306rpx;

							text {
								font-size: 26rpx;
								color: #151F38;
								font-weight: 800;

							}

							.stock {
								font-size: 24rpx;
								color: #878C9A;
								margin-bottom: 14rpx;
								margin-top: 10rpx;
							}

							.price {
								display: flex;

								.num {
									font-size: 24rpx;
									color: #FF3A3A;
								}

								.del {
									font-size: 24rpx;
									color: #BCC1CA;
									margin-left: 19rpx;
								}
							}
						}

					}

					.right {
						background-color: #F83E3D;
						height: 48rpx;
						line-height: 48rpx;
						text-align: center;
						font-size: 26rpx;
						color: #fff;
						padding: 0 30rpx;
						border-radius: 24rpx;
					}

				}
			}
		}
	}
</style>