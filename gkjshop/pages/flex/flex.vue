<template>
	<view>
		<view>
			flex 基本语法
		</view>
		<view class="cnt">
			<!-- 标签名称.类选择器 tab 键 -->
			<view class="item">内容1</view>
			<view class="item">内容2</view>
			<view class="item">内容3</view>
		</view>
		<view class="jgq">
			<view class="jgg-item">
				<image src="http://106.52.75.114/uploads/attach/2023/02/20230208/1d6c47741a776caf16530621ff4ed359.png" mode="" class="cover"></image>
				<text class="title">积分商城</text>
			</view>
			
			<view class="jgg-item">
				<image src="http://106.52.75.114/uploads/attach/2023/02/20230208/1d6c47741a776caf16530621ff4ed359.png" mode="" class="cover"></image>
				<text class="title">积分商城</text>
			</view>
			
			<view class="jgg-item">
				<image src="http://106.52.75.114/uploads/attach/2023/02/20230208/1d6c47741a776caf16530621ff4ed359.png" mode="" class="cover"></image>
				<text class="title">积分商城</text>
			</view>
			
			<view class="jgg-item">
				<image src="http://106.52.75.114/uploads/attach/2023/02/20230208/1d6c47741a776caf16530621ff4ed359.png" mode="" class="cover"></image>
				<text class="title">积分商城</text>
			</view>
			
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				
			}
		},
		methods: {
			
		}
	}
</script>

<style lang="less">
	
	.cnt{
		display: flex;
		flex-direction: row;
		// flex-direction: column;
		justify-content: space-between;
		
		.item{
			border: 1px solid #000;
		}
	}
	.jgq{
		display: flex;
		justify-content: space-between;
		.jgg-item{
			// border: 1px solid #000;
			display: flex;
			flex-direction: column;
			align-items: center;
			.cover{
				width: 100rpx;
				height: 100rpx;
			}
		}
	}

</style>
