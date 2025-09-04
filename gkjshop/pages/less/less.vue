<template>
	<view>
		<view class="">
			less 的学习
		</view>
		<view class="less-cnt">
			less-cnt less 基本学习
		</view>
		<view class="title">
			我的标题
		</view>
		
		<view class="cnt">
			<view class="list">
				<view class="item">
					我的内层的元素
				</view>
			</view>
			<view class="bottom">
				<view class="sub-title">
					我的子标题
				</view>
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

<!-- style 里面可以写 lang 属性，代表开启 less 语法 -->
<style lang="less">
	/* less 变量 */
	 /* var a = 12; */
	 /* int b = 12; */
	@color: #f00;
	 
	 .less-cnt{
		 background-color: @color;
	 }
	 
	 .title{
		 width: 200px + 20px;
		 height: 200px - 50px;
		 padding: (10px / 2);
		 border: 1px * 5 solid #000;
		 color: @color;
	 }
	 
	 // 语法 嵌套
	  .cnt{
		  .list .item{
		  		 color: @color;
		  }
		  .bottom .sub-title{
		  		 color: @color;
		  }
		  
	  }
	 

</style>
