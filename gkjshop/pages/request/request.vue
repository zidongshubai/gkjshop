<template>
	<view>
		<view>演示一下前端如何发送网络请求，获取数据</view>
		<button @click="requestHandler">按钮（点击按钮发送网络请求）</button>
		<view class="list">
			<view class="item" v-for="item in list">
				<view>商品的名称：{{ item.store_name }}</view>
				<view>商品的封面：<image :src="item.image" mode=""></image>
				</view>
				<view>商品的价格： {{item.price}}</view>
				<view>========</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				list: [],
			}
		},
		// 生命周期函数
		created() {
			this.getJinpinByApi();
		},
		methods: {
			getJinpinByApi() {
				uni.request({
					url: 'http://106.52.75.114//api/home/products?page=1&limit=3&type=6&newsOrder=&salesOrder=&selectId=&selectType=0',
					success: (res) => {
						console.log(res);
						console.log('接口返回的数据');
						console.log(res.data.data.list);
						this.list = res.data.data.list; // [{}, {}]
					}
				});
			},
			requestHandler() {

			}
		}
	}
</script>

<style>

</style>