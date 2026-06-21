<template>
	<view class="box">
		<view class="fixedTop">
			<!-- <view
			  class="tui-status-bar"
			  :style="{ height: statusBarHeight + 'px' }"
			></view> -->
			<!-- <view class="btn" :style="{height:height+'px'}">
				<image src="https://doctor.sdxxtop.com/img/tools/teleprompterClone.png" @click="showBackPopUp = !showBackPopUp"></image>
				<image v-if="showTextPopUp" src="https://doctor.sdxxtop.com/img/tools/teleprompterShow.png" @click="showTextPopUp = false"></image>
				<image v-else src="https://doctor.sdxxtop.com/img/tools/teleprompterUnShow.png" @click="showTextPopUp = true"></image>
			</view> -->
			<view class="textPopUp" v-if="showTextPopUp" :style="'margin-top:'+dragPopUpHeight+'px'" @touchmove="handleTouchMovePopUp" @touchstart="touchstartPopUp($event)">
				<view class="text" :style="{ height: dragHeight + 'px',color:textColor }">
					<scroll-view scroll-y :style="{ height: dragHeight + 'px' }" lower-threshold="0" :scroll-top="scrollTop" @scrolltolower="scrollBottom">
						昨天，我整理书架时，偶然翻到了一本旧日记。封面上积了一层薄薄的灰，我轻轻擦去，翻开第一页，字迹已经有些模糊。那是十年前的我写下的，记录着一些琐碎的日常：今天吃了什么，遇见了谁，心情如何。<br/>读到其中一页，我忍不住笑了。那天我因为错过了一班公交车，心情低落，却在车站遇到了一只流浪猫。它蹭了蹭我的腿，我蹲下来摸了摸它的头，突然觉得一切都没那么糟糕了。<br/>但现在，那只猫早已不知去向，车站也翻新了好几次。时间总是这样，悄无声息地带走一些东西，又留下一些回忆。<br/>我合上日记，走到窗前。外面的天空阴沉沉的，像是要下雨。远处传来孩子们的笑声，他们在追逐打闹，像极了当年的我。<br/>生活就是这样，充满了偶然与必然。我们会因为一些小事而开心，也会因为一些遗憾而难过。但正是这些瞬间，组成了我们独一无二的人生。
					</scroll-view>
				</view>
				<!-- <view class="textBtn">
					<image @click="teleprompterSet" src="https://doctor.sdxxtop.com/img/tools/teleprompterSet.png"></image>
					<image @click="teleprompterLog" src="https://doctor.sdxxtop.com/img/tools/teleprompterLog.png"></image>
					<image @touchmove.stop="handleTouchMove" @touchstart="touchstart($event)" src="https://doctor.sdxxtop.com/img/tools/teleprompterZoom.png"></image>
				</view> -->
			</view>
			<view class="backPopUp" v-if="showBackPopUp">
				<text></text>
				<view @click="quit">
					<image src="https://doctor.sdxxtop.com/img/tools/teleprompterBack.png"></image>
					<text>退出拍摄页</text>
				</view>
				<view @click="againTake">
					<image src="https://doctor.sdxxtop.com/img/tools/teleprompterAgain.png"></image>
					<text>重新拍摄</text>
				</view>
			</view>
		</view>
		<view class="content">
			<camera :device-position="devicePosition ? 'back' : 'front'" flash="off" @error="loadCameraError" :style="{width: '100%', height: winHeight+'px'}"></camera>
		</view>
		<!-- 开始录制 -->
		<view class="start">
			<view style="margin-bottom: 30rpx; font-size: 20px;">
				{{time}}
			</view>
			<button v-if="isVoiceStart" style="border-radius: 50%;" @tap="startRecord" type="primary"><uni-icons type="mic-filled" color="#fff"></uni-icons></button>
			<button v-else  style="border-radius: 50%;" @tap="endRecord" type="warn"><uni-icons type="circle-filled" color="#fff"></uni-icons></button>
			<!-- <button @tap="playVoice">播放录音</button> -->
		</view>
		<!-- 蒙层 -->
		<view class="mongolian" v-if="mongolian">
			<view class="colorBox">
				<view v-for="(item,index) in 9" :class="chooseColorIndex == index ? 'chooseColor' : '' " @click="chooseColor(index)"></view>
			</view>
		</view>
		<!-- 修改编写 -->
		<view class="editText" v-if="editTextPopUp" :style="{ marginTop : ( statusBarHeight + 44 ) +'px' }">
			<view class="editTextTitle">
				<text @click="cancelText">取消</text>
				<text>修改编写</text>
				<text @click="confirmText">确认</text>
			</view>
			<view class="editTextContent">
				<textarea maxlength="-1" v-model="text" :style="'height:'+(winHeight-200)+'px;'" placeholder="请输入或粘贴"></textarea>
			</view>
		</view>
	</view>
</template>
 
<script>
	import jpTime from '@/components/jp-time/index.vue'
	// import { Debounce } from "@/utils/debounce.js";
	const recorderManager = uni.getRecorderManager();
const innerAudioContext = uni.createInnerAudioContext();

innerAudioContext.autoplay = true;
	export default {
		components: {jpTime},
		data(){
			return {
				// 手机高度
				winHeight: 0,
				//状态栏高度
				statusBarHeight: 0, 
				//header高度
				height: 44, 
				// 显示提词器弹窗
				showTextPopUp:true,
				// 触摸开始的Y坐标
				startY: 0, 
				// 拖动区域的高度
				dragHeight: 600, 
				// 最大高度限制
				maxHeight: 450 ,
				// 整个弹窗触摸开始y的坐标
				startPopUpY:0,
				// 拖动区域的高度
				dragPopUpHeight: 0, 
				// 选中颜色下标
				chooseColorIndex:0,
				// 动态字体颜色
				textColor:"#FFFFFF",
				// 是否显示蒙层
				mongolian:false,
				// 内容
				text:"",
				// 编辑文字弹窗
				editTextPopUp:false,
				// 相机内置
				ctx:null,
				// 录制生成的视频
				createVideoUrl:'https://xxx/jinan_demo/video/20240328/d8a426d9a9ef37b2a28040fbcd470f28.mp4',
				// 是否开始录制
				isStartRecord:false,
				// 前后置摄像头  true：前置 false：后置
				devicePosition:true,
				// 录制时长
				recordTime:0,
				// 录制时长定时器
				recordTimeFun:null,
				// 显示返回弹窗
				showBackPopUp:false,
				// 提词器移动定时事件
				scrollTopTimeFun:null,
				// 滚动条位置
				scrollTop:0,
				isVoiceStart: true,
				time: '00:00:00',
				timer: null,
				startTime: null,
			}
		},
		created() {
			uni.getSystemInfo({
			  success: (res) => {
			    this.statusBarHeight = res.statusBarHeight
			  }
			})
		},
		onLoad(option) {
			var that = this;
			if(option.text){
				this.text = option.text
			}
			uni.getSystemInfo({
				success: function(res) {
					that.winHeight = res.windowHeight
				},
			});
		},
		onReady() {
			this.ctx = uni.createCameraContext();
		},
		methods:{
			startRecord() {
				console.log('开始录音');
				this.isVoiceStart = false;
				uni.showToast({
					title: "已开始录制"
				})
				this.startTimer()
				recorderManager.start();
			},
			endRecord() {
				console.log('录音结束');
				this.isVoiceStart = true;
				uni.showToast({
					title: "录制结束"
				})
				clearInterval(this.timer)
				uni.showModal({
					title: '提示',
					content: '上传成功，最后请录制或上传一段讲话时的面部视频',
					showCancel: false,
					success: function (res) {
						if (res.confirm) {
							uni.chooseVideo({
								sourceType: ['camera', 'album'],
								success: function (res) {
									const tempVideoPath = res.tempFilePath;
									uni.showLoading({
										title: "检测中，请稍候",
									})
									setTimeout(function() {
										uni.hideLoading();
										uni.navigateTo({
											url: "/pages/result/result"
										})
									}, 3000)
								},
								fail:(res)=>{
									console.log(res)
									// uni.showToast({
									// 	title: '视频时间过长',
									// 	icon:"none"
									// });
								}
							});
						}
					}
				});
				recorderManager.stop();
			},
			playVoice() {
				console.log('播放录音');
	
				if (this.voicePath) {
					innerAudioContext.src = this.voicePath;
					innerAudioContext.play();
				}
			},
			
			// 计时
			startTimer() {
			  this.startTime = Date.now()
			  this.timer = setInterval(() => {
				const elapsed = Math.floor((Date.now() - this.startTime) / 1000)
				this.time = this.formatTime(elapsed)
			  }, 1000)
			},
		
			// 时间格式化
			formatTime(time) {
			  const hours = Math.floor(time / 3600)
			  const minutes = Math.floor((time % 3600) / 60)
			  const seconds = Math.floor(time % 60)
		
			  return `${this.pad(hours)}:${this.pad(minutes)}:${this.pad(seconds)}`
			},
			// 数字补零
			pad(num) {
			  return num.toString().padStart(2, '0')
			}
		}
	}
</script>
 
<style lang="scss" scoped>
	.box{
		position: fixed;
		top: 0;
		left: 0;
		bottom: 0;
		right: 0;
		background-color: #d5f1fd;
		.fixedTop{
			background-color: black;
			position: fixed;
			width: 100%;
			top: 10rpx;
			left: 0;
			z-index: 123;
			.tui-status-bar {
			  width: 100%;
			}
			.btn{
				padding-right: 250rpx;
				display: flex;
				align-items: center;
				justify-content: space-between;
				padding-left: 30rpx;
				image{
					width: 50rpx;
					height: 50rpx;
				}
			}
			.textPopUp{
				position: absolute;
				top:100%;
				left: 50%;
				z-index: 123;
				width: 90%;
				box-sizing: border-box;
				background-color: #00000050;
				padding: 30rpx;
				border-radius: 20rpx;
				transform: translateX(-50%);
				.text{
					font-size: 35rpx;
					color: #FFFFFF;
					line-height: 63rpx;
					overflow: hidden;
				}
				.textBtn{
					margin-top: 60rpx;
					display: flex;
					align-items: center;
					justify-content: space-between;
					image{
						width: 43rpx;
						height: 43rpx;
					}
					image:nth-of-type(1){
						height: 36rpx
					}
					image:nth-of-type(2){
						width: 35rpx;
						height: 35rpx;
					}
				}
			}
			.backPopUp{
				position: absolute;
				top: 115%;
				left: 20rpx;
				z-index: 1111;
				background-color: white;
				border-radius: 20rpx;
				font-size: 28rpx;
				&>text{
					border-color: #ff450000 #ff450000 white #ff450000;
					display: inline-block;
					width: 0;
					height: 0;
					border-width: 20rpx;
					border-style: solid;
					position: absolute;
					top: 0%;
					transform: translateY(-90%);
					left: 15rpx;
				}
				&>view{
					padding: 30rpx;
					display: flex;
					align-items: center;
					&>image{
						width: 32rpx;
						height: 32rpx;
						margin-right: 20rpx;
					}
				}
				&>view:nth-of-type(1){
					border-bottom: 2rpx solid #EFEFEF;
					color: #621AA4;
					&>image{
						width: 40rpx;
						height: 32rpx;
					}
				}
			}
		}
		.start{
			position: fixed;
			bottom: 40rpx;
			left: 50%;
			transform: translateX(-50%);
			display: flex;
			align-items: center;
			flex-direction: column;
			
			&>image{
				width: 120rpx;
				height: 120rpx;
			}
			.turn{
				margin-left: 80rpx;
				text-align: center;
				image{
					height: 35rpx;
					width: 42rpx;
				}
				font-size: 28rpx;
				color: #FFFFFF;
			}
			.time{
				font-size: 38rpx;
				color: #FFFFFF;
				position: absolute;
				top: -80%;
				left: 50%;
				transform: translateX(-50%);
			}
		}
		.mongolian{
			position: fixed;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			background-color: #000000;
			.colorBox{
				position: absolute;
				bottom: 200rpx;
				left: 50%;
				transform: translateX(-50%);
				display: flex;
				align-items: center;
				justify-items: center;
				.chooseColor{
					border: 2rpx solid white;
				}
				view{
					width: 63rpx;
					height: 63rpx;
				}
				view:nth-of-type(1){
					background-color: white;
				}
				view:nth-of-type(2){
					background-color: #424242;
				}
				view:nth-of-type(3){
					background-color: #000000;
				}
				view:nth-of-type(4){
					background-color: #FA797D;
				}
				view:nth-of-type(5){
					background-color: #FB6F24;
				}
				view:nth-of-type(6){
					background-color: #F9D63C;
				}
				view:nth-of-type(7){
					background-color: #77E46F;
				}
				view:nth-of-type(8){
					background-color: #5A95EF;
				}
				view:nth-of-type(9){
					background-color: #998BFC;
				}
			}
		}
		.editText{
			position: fixed;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			background-color: white;
			z-index: 123;
			border-radius: 20rpx 20rpx 0 0;
			.editTextTitle{
				display: flex;
				align-items: center;
				justify-content: space-between;
				padding: 30rpx 20rpx;
				border-bottom: 2rpx solid #D8D8D8;
				text:nth-of-type(1){
					font-size: 28rpx;
					color: #666666;
				}
				text:nth-of-type(2){
					font-size: 32rpx;
				}
				text:nth-of-type(3){
					font-size: 28rpx;
					color: #621AA4;
				}
			}
			.editTextContent{
				padding: 20rpx;
				textarea{
					width: 100%;
				}
			}
		}
	}
</style>