<template>
  <div class="top-nav">
    <div class="logo-section">
      <div class="logo">灵</div>
      <div class="title-group">
        <h1>灵境万象 · AI 机器人巡检中枢</h1>
        <div class="subtitle">LingJing Omni Patrol · Robotics & Vision AI Control</div>
      </div>
    </div>

    <div class="scene-selector">
      当前园区：深业上城 · 中央公园 ▾
    </div>

    <div class="status-cards">
      <div class="status-card">
        <div class="label">今日巡检覆盖率</div>
        <div class="value">{{ coverage }}%</div>
      </div>
      <div class="status-card">
        <div class="label">实时在线机器人</div>
        <div class="value">{{ onlineRobots }} 台</div>
      </div>
      <div class="status-card">
        <div class="label">当前告警</div>
        <div class="value warning">{{ alerts }} 条</div>
      </div>
    </div>

    <div class="datetime">
      <div class="time">{{ currentTime }} | 多云 23°C</div>
      <div class="date">{{ currentDate }}</div>
    </div>

    <button class="ai-assistant-btn">
      ⚡ AI 巡检助手
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const coverage = ref(96.4)
const onlineRobots = ref(12)
const alerts = ref(4)
const currentTime = ref('')
const currentDate = ref('')

let timer = null

const updateTime = () => {
  const now = new Date()
  const hours = String(now.getHours()).padStart(2, '0')
  const minutes = String(now.getMinutes()).padStart(2, '0')
  currentTime.value = `${hours}:${minutes}`

  const year = now.getFullYear()
  const month = String(now.getMonth() + 1).padStart(2, '0')
  const day = String(now.getDate()).padStart(2, '0')
  const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
  currentDate.value = `${year}-${month}-${day} · ${weekdays[now.getDay()]}`
}

onMounted(() => {
  updateTime()
  timer = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<style scoped>
.top-nav {
  background: rgba(10, 15, 30, 0.8);
  backdrop-filter: blur(10px);
  padding: 16px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid rgba(45, 225, 255, 0.2);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 16px;
}

.logo {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #2de1ff 0%, #9c6bff 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: bold;
  color: white;
  box-shadow: 0 0 20px rgba(45, 225, 255, 0.5);
}

.title-group h1 {
  font-size: 20px;
  font-weight: 600;
  background: linear-gradient(90deg, #2de1ff 0%, #9c6bff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.title-group .subtitle {
  font-size: 11px;
  color: #7b8794;
  margin-top: 2px;
}

.scene-selector {
  background: rgba(45, 225, 255, 0.1);
  border: 1px solid rgba(45, 225, 255, 0.3);
  padding: 8px 16px;
  border-radius: 8px;
  color: #2de1ff;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.3s;
}

.scene-selector:hover {
  background: rgba(45, 225, 255, 0.2);
}

.status-cards {
  display: flex;
  gap: 20px;
}

.status-card {
  background: rgba(20, 25, 40, 0.6);
  border: 1px solid rgba(45, 225, 255, 0.2);
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 12px;
}

.status-card .label {
  color: #7b8794;
  margin-bottom: 4px;
}

.status-card .value {
  color: #2de1ff;
  font-size: 16px;
  font-weight: 600;
}

.status-card .value.warning {
  color: #ff6b3d;
}

.datetime {
  text-align: right;
}

.datetime .time {
  font-size: 18px;
  color: #e0e6ed;
}

.datetime .date {
  font-size: 11px;
  color: #7b8794;
  margin-top: 2px;
}

.ai-assistant-btn {
  background: linear-gradient(135deg, #9c6bff 0%, #2de1ff 100%);
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  color: white;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 4px 15px rgba(156, 107, 255, 0.4);
  transition: all 0.3s;
}

.ai-assistant-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(156, 107, 255, 0.6);
}
</style>
