<template>
	<view class="wrap">

		<view class="logo">
			<image src="http://106.52.75.114/uploads/attach/2023/02/20230208/75b99af6953cb55b97ffb22c922b273e.png"
				mode="widthFix"></image>
		</view>

		<view class="login-form">
			<u--form :model="userInfo" :rules="rules" ref="uForm" labelPosition="left">
				<u-form-item label="账号" prop="account" borderBottom>
					<u--input v-model="userInfo.account" placeholder="请选择用户名"></u--input>
				</u-form-item>

				<u-form-item label="密码" prop="password" borderBottom>
					<u--input type="password" v-model="userInfo.password" placeholder="请选择密码"></u--input>
				</u-form-item>

			</u--form>

			<u-button @click="submit" type="success">提交</u-button>
		</view>

	</view>
</template>

<script>
	export default {
		name: 'testLogin',
		data() {
			return {
				uname: '',
				userInfo: {
					account: '16666666666',
					password: 'admin88',
				},
				rules: {
					'account': {
						type: 'string',
						required: true,
						message: '请填写姓名',
						trigger: ['blur', 'change']
					},
					'password': {
						type: 'string',
						required: true,
						message: '请填写密码',
						trigger: ['blur', 'change']
					},

				},

			};
		},
		methods: {

			loginHandler() {
				if (this.userInfo.account == '') {
					uni.showToast({
						title: '手机号不能为空',
						icon: 'none'
					})
					return;
				}
				if (this.userInfo.password == '') {
					uni.showToast({
						title: '密码不能为空',
						icon: 'none'
					})
					return;
				}

				// 验证必须是手机号，使用 js 里面正则
				// 手机号码的正则如何书写？
				const regex = /^1[3-9]\d{9}$/;
				if (!regex.test(this.userInfo.account)) {
					uni.showToast({
						title: '手机号码不合法',
						icon: 'none'
					})
					return;
				}

				// 用户输入的信息合法后，调用后端提供的登录接口进行登录

				uni.request({
					url: 'http://106.52.75.114/api/login',
					method: 'POST',
					data: {
						account: this.userInfo.account,
						password: this.userInfo.password,
					},
					success: (res) => {
						// console.log('res 登录', res);
						
						if (res.data.status == 200) {
							// 0. 还需要将用户登录的凭证存储，方便下一次请求需要鉴权的接口进行携带
							// localStorage.setItem('token', res.data.data.token);
							uni.setStorageSync('token', res.data.data.token);

							// 1. 用户名和密码合法 则前往用户中心或者是首页（由于我们的首页和个人中心页面是底部的 tabbar 页面，跳转的时候要使用 uni.switchTab）
							uni.switchTab({
								url: '/pages/index/index'
							})

						} else {
							uni.showToast({
								title: res.data.msg
							})
						}
					}
				})
			},
			submit() {
				this.$refs.uForm.validate().then(async (res) => {
					// uni.showToast({
					// 	title: '校验通过',
					// 	icon: 'success'
					// })
					this.loginHandler();

				}).catch(errors => {
					uni.showToast({
						title: '校验失败',
						icon: 'error'
					})
				})
			}
		},
		onReady() {
			//如果需要兼容微信小程序，并且校验规则中含有方法等，只能通过setRules方法设置规则。
			this.$refs.uForm.setRules(this.rules)
		},
	}
</script>

<style lang="less">
	.wrap {
		display: flex;
		flex-direction: column;
		align-items: center;
		width: 100%;
		padding-top: 100rpx;



		.logo {
			width: 200rpx;
			height: 200rpx;
			margin-bottom: 100rpx;

			image {
				width: 100%;
				height: 100%;
			}
		}

		.login-form {
			width: 100%;
			box-sizing: border-box;
			padding: 20px;
		}
	}
</style>