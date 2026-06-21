<template>
  <view class="home">
	<image src="/static/images/jg.jpg" style="width: 100%;" mode="widthFix"></image>
  	
	<view class="body">
		<!-- <view class="first">
			您的姿态数据编码结果如下：
		</view>
		<u-line></u-line>
		
		<view class="pic1">
			<view class="pic1">
				<image src="../../static/images/12.png" mode="aspectFill"></image>
			</view>
		</view>
		
		<view class="second">
			您的面部表情数据编码结果如下：
		</view>
		<u-line></u-line>
		
		<view class="pic2">
			<view class="pic2">
				<image src="../../static/images/13.png" mode="aspectFill"></image>
			</view>
		</view>
		
		<view class="third">
			您的语音数据编码结果如下：
		</view>
		<u-line></u-line>
		
		<view class="pic3">
			<view class="pic3">
				<image src="../../static/images/14.png" mode="aspectFill"></image>
			</view>
		</view> -->
		
		<view class="result">
			根据如下检测模型检测：
		</view>
		<u-line></u-line>
		
		<view class="resPic" style="height: 150px;">
			
			<image src="../../static/images/11.jpg" mode="scaleToFill"></image>
		</view>
		
		
	</view>
	<view class="body" style="margin-top: 15rpx;">
		<view class="result">
			模型得出的患病概率为：
		</view>
		<u-line></u-line>
		
		<view class="resPic" style="height: 300rpx; display: flex;justify-content: center;align-items: center;">
			
			<l-liquid :current.sync="modelVale" :percent="target" outline>

			    <text style="font-size: 30px;">{{modelVale}}%</text>
			</l-liquid>
		</view>
	</view>
	
	<view class="foot">
		<view class="resultTxt">
			综合分析，我们对您的健康评估是：
		</view>
		<u-line></u-line>
		
		<view class="low" v-if="resultArray==1">
			<text class="score">早期倾向</text>
			<text class="description">建议您及时前往医院检查！</text>
		</view>
		
		<view class="one" v-else>
			<text class="score">无早期倾向</text>
			<text class="description">非常棒，继续健康生活吧！</text>
		</view>
		

	</view>
  </view>
</template>

<script>
export default {
	data() {
		return {
			resultArray: 0, //修改检测：结果 1 : 早期倾向   0  健康
			modelVale: 0,
			target: 50
		};
	},
	  
	onLoad(e) {
		
		// this.target = Math.floor(Math.random() * 50) + 50 // 调整百分比范围 50 - 100
		this.target = Math.floor(Math.random() * 10) // 调整百分比范围 0 - 10
		console.log(this.modelVale)
		// this.detail=JSON.parse(decodeURIComponent(e.key));
		// // console.log(this.detail);
		// // console.log(this.detail.result);
		// this.resultArray=this.detail.result;
		// console.log(this.resultArray);
		
		
	},
	
	methods: {
		
	}
};
</script>

<style lang="scss">
.home{
	background-color: #f1f1f1;
	display: flex;
	flex-direction: column;	
	
	.head{
		background-color: #aaff00;
		border-radius: 50rpx;
		margin-left: 30rpx;
		margin-right: 30rpx;
		margin-top: 30rpx;
		margin-bottom: 15rpx;
		// border: 5rpx solid blue;
		
		.resContent{
			padding: 30rpx 30rpx;
		}
		
	}
	
	.body{
		background-color: #fff;
		border-radius: 25rpx;
		margin-left: 30rpx;
		margin-right: 30rpx;
		margin-top: 15rpx;
		margin-bottom: 15rpx;
		
		// border: 5rpx solid orangered;
		display: flex;
		flex-direction: column;
		
		.first{
			margin-top: 30rpx;
			margin-bottom: 15rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid greenyellow;
		}
		
		.pic1{
			margin-top: 30rpx;
			margin-bottom: 30rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid purple;
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: space-between;
			
			.pic1{
				display: flex;
				width: 100%;
				height: 400rpx;
				margin-bottom: 30rpx;
				// border: 5rpx solid blue;
				flex-direction: column;
				align-items: center;
				
				image{
					width: 100%;
					height: 100%;
					flex:1;
					border-radius: 20rpx;
				}
			}
		}
		
		.second{
			margin-top: 30rpx;
			margin-bottom: 15rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid greenyellow;
		}
		
		.pic2{
			margin-top: 30rpx;
			margin-bottom: 30rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid purple;
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: space-between;
			
			.pic2{
				display: flex;
				width: 100%;
				height: 400rpx;
				margin-bottom: 30rpx;
				// border: 5rpx solid blue;
				flex-direction: column;
				align-items: center;
				
				image{
					width: 100%;
					height: 100%;
					flex:1;
					border-radius: 20rpx;
				}
			}
		}
		
		.third{
			margin-top: 30rpx;
			margin-bottom: 15rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid greenyellow;
		}
		
		.pic3{
			margin-top: 30rpx;
			margin-bottom: 30rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid purple;
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: space-between;
			
			.pic3{
				display: flex;
				width: 100%;
				height: 400rpx;
				margin-bottom: 30rpx;
				// border: 5rpx solid blue;
				flex-direction: column;
				align-items: center;
				
				image{
					width: 100%;
					height: 100%;
					flex:1;
					border-radius: 20rpx;
				}
			}
		}
		
		.result{
			margin-top: 30rpx;
			margin-bottom: 15rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			// border: 5rpx solid greenyellow;
		}
		
		.resPic{
			display: flex;
			margin-top: 30rpx;
			margin-bottom: 60rpx;
			margin-left: 30rpx;
			margin-right: 30rpx;
			
			height: 400rpx;
			// border: 5rpx solid greenyellow;
			
			image{
				width: 100%;
				height: 100%;
				flex:1;
				border-radius: 20rpx;
			}
		}
		
	}
	
	.foot{
		background-color: #fff;
		border-radius: 25rpx;
		margin-left: 30rpx;
		margin-right: 30rpx;
		margin-top: 15rpx;
		margin-bottom: 30rpx;
		// border: 5rpx solid coral;
		
		.resultTxt{
			padding: 30rpx 30rpx;
		}
		
		.low{
			display: flex;
			flex-direction: column;
			margin: 70rpx 40rpx;
			align-items: center;
			justify-content: center;
			
			.score{
				font-size: 100rpx;
				color: #ff5e42;
				margin-bottom: 40rpx;
			}
		}
		
		
		.one{
			display: flex;
			flex-direction: column;
			margin: 70rpx 40rpx;
			align-items: center;
			justify-content: center;
			
			.score{
				font-size: 100rpx;
				color: #338aff;
				margin-bottom: 40rpx;
			}
		}

		
		
	}
	
}
</style>