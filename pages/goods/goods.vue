<template>
	<!--
	本页面模板教程：https://ext.dcloud.net.cn/plugin?id=2671
	uni-list 文档：https://ext.dcloud.net.cn/plugin?id=24
	uniCloud 文档：https://uniapp.dcloud.io/uniCloud/README
	unicloud-db 组件文档：https://uniapp.dcloud.io/uniCloud/unicloud-db
	DB Schema 规范：https://uniapp.dcloud.net.cn/uniCloud/schema
	 -->
	<view class="list">
		<!-- 刷新页面后的顶部提示框 -->
		<!-- 当前弹出内容没有实际逻辑 ，可根据当前业务修改弹出提示 -->
		<!-- <view class="tips" :class="{ 'tips-ani': tipShow }">为您更新了10条最新新闻动态</view> -->
		<!-- <unicloud-db ref="udb" v-slot:default="{data, loading, error, options}" :options="formData" :collection="collection"
		 :field="field" @load="load">-->
			<!-- 基于 uni-list 的页面布局 -->
			<uni-list class="uni-list--waterfall">
				<!-- to 属性携带参数跳转详情页面，当前只为参考 -->
				<uni-list-item :border="false" class="uni-list-item--waterfall" title="自定义商品列表" v-for="item in goodsList" :key="item._id" :to="'/pages/detail/detail?id='+item._id+'&title='+item.name">
					<!-- 通过header插槽定义列表左侧图片 -->
					<template v-slot:header>
						<view class="uni-thumb shop-picture shop-picture-column">
							<image :src="item.goods_thumb" mode="aspectFill"></image>
						</view>
					</template>
					<!-- 通过body插槽定义商品布局 -->
					<template v-slot:body>
						<view class="shop">
							<view>
								<view class="uni-title">
									<text class="uni-ellipsis-2">{{ item.name }}</text>
								</view>
								<view>
									<text class="uni-tag hot-tag">{{ item.goods_tip }}</text>
									<text v-for="tag in item.tag" :key="tag" class="uni-tag">{{ tag }}</text>
								</view>
							</view>
							<view>
								<view class="shop-price">
									<text>¥</text>
									<text class="shop-price-text">{{ item.goods_price }}</text>
									<text>.00</text>
								</view>
								<view class="uni-note">{{ item.comment_count }}条评论 月销量 {{ item.month_sell_count }}</view>
								<view class="uni-note ellipsis">
									<text class="uni-ellipsis-1">{{ item.shop_name }}</text>
									<text class="uni-link">进店 ></text>
								</view>
							</view>
						</view>
					</template>
					
				</uni-list-item>
			</uni-list>
			<!-- 通过 loadMore 组件实现上拉加载效果，如需自定义显示内容，可参考：https://ext.dcloud.net.cn/plugin?id=29 -->
			<!-- <uni-load-more v-if="loading || options.status === 'noMore' " :status="options.status" /> -->
		<!-- </unicloud-db> -->
	</view>
</template>

<script>
	export default {
		components: {},
		data() {
			return {
				// 数据表名
				collection: 'opendb-mall-goods',
				// 查询字段，多个字段用 , 分割
				field: 'goods_thumb,name,goods_tip,tag,goods_price,comment_count,month_sell_count,shop_name',
				formData: {
					status: 'loading', // 加载状态
				},
				goodsList: [{
					_id: 1,
					goods_thumb: '/static/images/goods1.bmp',
					name:'帕金森手部康复训练器材家用握力器家用套装',
					goods_tip: '握力器',
					tag: ['康复', '器材'],
					goods_price: 32,
					comment_count: 33,
					month_sell_count: 98,
					shop_name: '品牌入驻'
				},
				{
					_id: 2,
					goods_thumb: '/static/images/goods2.bmp',
					name:'握力器老人康复器械球手部训练器材家用帕金森锻炼病人',
					goods_tip: '握力器',
					tag: ['康复', '器材'],
					goods_price: 8,
					comment_count: 97,
					month_sell_count: 155,
					shop_name: '品牌入驻'
				},
				{
					_id: 3,
					goods_thumb: '/static/images/goods4.bmp',
					name:'康复训练器材老人家用帕金森手脚上下肢走路锻炼',
					goods_tip: '上下肢训练',
					tag: ['康复', '器材'],
					goods_price: 32,
					comment_count: 103,
					month_sell_count: 287,
					shop_name: '品牌入驻'
				},
				{
					_id: 4,
					goods_thumb: '/static/images/goods3.bmp',
					name:'康复训练器材帕金森老人家用手部下肢按摩锻炼',
					goods_tip: '下肢训练',
					tag: ['康复', '器械'],
					goods_price: 137,
					comment_count: 18,
					month_sell_count: 98,
					shop_name: '品牌入驻'
				},
				{
					_id: 5,
					goods_thumb: '/static/images/goods5.bmp',
					name:'康复训练器材老人家用帕金森腿部肌肉上下肢锻炼',
					goods_tip: '上下肢训练',
					tag: ['康复', '器械'],
					goods_price: 13,
					comment_count: 88,
					month_sell_count: 153,
					shop_name: '品牌入驻'
				},{
					_id: 6,
					goods_thumb: '/static/images/goods6.bmp',
					name:'抗阻圈中老年人专用帕金森腿部四肢肌肉锻炼康复训练器材工具',
					goods_tip: '抗阻圈',
					tag: ['康复', '器材'],
					goods_price: 81,
					comment_count: 37,
					month_sell_count: 102,
					shop_name: '品牌入驻'
				},{
					_id: 7,
					goods_thumb: '/static/images/goods7.bmp',
					name:'康复训练器材帕金森老人家用手部下肢按摩锻炼',
					goods_tip: '手部下肢训练',
					tag: ['康复', '器材'],
					goods_price: 79,
					comment_count: 20,
					month_sell_count: 75,
					shop_name: '品牌入驻'
				},
				{
					_id: 8,
					goods_thumb: '/static/images/goods8.png',
					name:'帕金森病健康管理手册 徐欣主编 大字版 附音频',
					goods_tip: '医学书籍',
					tag: ['书籍', '医疗'],
					goods_price: 32,
					comment_count: 13,
					month_sell_count: 88,
					shop_name: '品牌入驻'
				},
				{
					_id: 9,
					goods_thumb: '/static/images/goods9.png',
					name:'帕金森病康复指南',
					goods_tip: '医学书籍',
					tag: ['康复', '书籍'],
					goods_price: 62,
					comment_count: 24,
					month_sell_count: 102,
					shop_name: '品牌入驻'
				},
				{
					_id: 10,
					goods_thumb: '/static/images/goods10.png',
					name:'【全两册】帕金森病防治必读+帕金森病导引康复法图解',
					goods_tip: '医学书籍',
					tag: ['防治','康复'],
					goods_price: 12,
					comment_count: 52,
					month_sell_count: 159,
					shop_name: '品牌入驻'
				},
				],
				tipShow: false ,// 是否显示顶部提示框
				
			};
		},
		onLoad() {},
		methods: {
			// load(data, ended) {
			// 	if (ended) {
			// 		this.formData.status = 'noMore'
			// 	}
			// }
		},
		/**
		 * 下拉刷新回调函数
		 */
		onPullDownRefresh() {
			this.formData.status = 'more'
			this.$refs.udb.loadData({
				clear: true
			}, () => {
				this.tipShow = true
				clearTimeout(this.timer)
				this.timer = setTimeout(()=>{
					this.tipShow  = false
				},1000)
				uni.stopPullDownRefresh()
			})
		},
		/**
		 * 上拉加载回调函数
		 */
		onReachBottom() {
			this.$refs.udb.loadMore()
		},
	};
</script>

<style lang="scss">
	@import '@/common/uni-ui.scss';

	page {
		display: flex;
		flex-direction: column;
		box-sizing: border-box;
		background-color: #efeff4;
		min-height: 100%;
		height: auto;
	}

	.tips {
		color: #67c23a;
		font-size: 14px;
		line-height: 40px;
		text-align: center;
		background-color: #f0f9eb;
		height: 0;
		opacity: 0;
		transform: translateY(-100%);
		transition: all 0.3s;
	}

	.tips-ani {
		transform: translateY(0);
		height: 40px;
		opacity: 1;
	}

	.shop {
		flex: 1;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
	}

	.shop-picture {
		width: 110px;
		height: 110px;
	}

	.shop-picture-column {
		width: 100%;
		height: 170px;
		margin-bottom: 10px;
	}

	.shop-price {
		margin-top: 5px;
		font-size: 12px;
		color: #ff5a5f;
	}

	.shop-price-text {
		font-size: 16px;
	}

	.hot-tag {
		background: #ff5a5f;
		border: none;
		color: #fff;
	}

	.button-box {
		height: 30px;
		line-height: 30px;
		font-size: 12px;
		background: #007AFF;
		color: #fff;
	}

	.uni-link {
		flex-shrink: 0;
	}

	.ellipsis {
		display: flex;
		overflow: hidden;
	}

	.uni-ellipsis-1 {
		overflow: hidden;
		white-space: nowrap;
		text-overflow: ellipsis;
	}

	.uni-ellipsis-2 {
		overflow: hidden;
		text-overflow: ellipsis;
		display: -webkit-box;
		-webkit-line-clamp: 2;
		-webkit-box-orient: vertical;
	}


	// 默认加入 scoped ，所以外面加一层提升权重
	.list {
		.uni-list--waterfall {

			/* #ifndef H5 || APP-VUE */
			// 小程序 编译后会多一层标签，而其他平台没有，所以需要特殊处理一下
			::v-deep .uni-list {
			/* #endif */
				display: flex;
				flex-direction: row;
				flex-wrap: wrap;
				padding: 5px;
				box-sizing: border-box;
				 
				/* #ifdef H5 || APP-VUE */
				// h5 和 app-vue 使用深度选择器，因为默认使用了 scoped ，所以样式会无法穿透
				::v-deep
				/* #endif */
				  .uni-list-item--waterfall {
					width: 50%;
					box-sizing: border-box;
					.uni-list-item__container {
						display: flex;
						padding: 5px;
						flex-direction: column;
					} 
					
				}

			/* #ifndef H5 || APP-VUE */
			}
			/* #endif */
		}
	}
</style>
