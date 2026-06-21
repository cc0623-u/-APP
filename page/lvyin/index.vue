<template>
	<view>
		<g-record
		@begin="recordBegin"
		@cancel="recordCancel"
		@end="recordEnd"
		@starb="starb"
		:maxTime="1000*60*60*10"
		content="清晨的第一缕阳光，犹如希望的使者，轻轻唤醒沉睡的世界。新的一天，我们满怀激情与梦想，以坚定的步伐，勇敢地迈向未来。让我们用微笑和积极的心态，去迎接每一个挑战，让正能量充满生活的每一个角落，共同书写属于我们的精彩篇章！"
		maxTimeTips="Tips:最大录音时长10小时"
		style="height: 100vh;width:100vw;display: flex;">
		</g-record>
	</view>
</template>

<script>
	import gRecord from '../../components/ticiqwean-lin/ticiqwean-lin'
	export default {
		components: {
			gRecord
		},
		data() {
			return {
				
			}
		},
		onLoad() {
			
		},
		methods:{
			recordBegin(){
				console.log('录音开始')
			},
			recordCancel(){
				console.log('录音取消')
			},
			recordEnd(data){
				console.log('录音结束',data)
			},
			
		},
		
	}
</script>

<style>  

</style>