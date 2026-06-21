<template>
  <view class="countdown">
    <text class="countdown-text">{{time}}</text>
  </view>
</template>

<script>
export default {
  props: {
    times: {
      type: String,
      default: ''
    },
	endTime:{
		type: String,
		default: ''
	}
  },

  data() {
    return {
      timer: null,
      startTime: 0,
      duration: 0,
      time: '00:00:00'
    }
  },
  mounted() {
    if (this.times) {
      this.duration = this.parseDuration(this.times)
      this.startCountdown()
    } else {
      this.startTimer()
    }
	if (this.endTime) {
		let that = this
	  let endTime = this.parseDuration(this.endTime)
	  setTimeout(()=>{
		 clearInterval(this.timer)
		 this.timer = null
		 that.$emit('arrive')
	  },endTime*1000)
	}
  },

  beforeDestroy() {
    clearInterval(this.timer)
  },

  methods: {
    // 解析时间
    parseDuration(times) {
      const parts = times.split(':')
      let duration = 0
      let unit = 1

      for (let i = parts.length - 1; i >= 0; i--) {
        duration += parseInt(parts[i], 10) * unit
        unit *= 60
      }

      return duration
    },

    // 倒计时
    startCountdown() {
      this.startTime = Date.now()
      this.timer = setInterval(() => {
        const remaining = this.duration - Math.floor((Date.now() - this.startTime) / 1000)
        if (remaining <= 0) {
          clearInterval(this.timer)
          this.$emit('done')
        } else {
          this.time = this.formatTime(remaining)
        }
      }, 1000)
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

<style scoped>
</style>
