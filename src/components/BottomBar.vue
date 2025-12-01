<template>
  <div class="bottom-bar">
    <div>
      <div class="section-title">机器人集群状态</div>
      <div class="robot-fleet">
        <div v-for="robot in robots" :key="robot.id" class="robot-item">
          <div class="robot-icon">{{ robot.icon }}</div>
          <div class="robot-info">
            <div class="robot-name">{{ robot.name }}</div>
            <div class="robot-status">{{ robot.status }}</div>
          </div>
          <div class="robot-battery">
            <svg width="50" height="50">
              <circle cx="25" cy="25" r="20" fill="none" :stroke="robot.batteryBg" stroke-width="4"/>
              <circle
                class="battery-circle"
                cx="25" cy="25" r="20"
                fill="none"
                :stroke="robot.batteryColor"
                stroke-width="4"
                :stroke-dasharray="circumference"
                :stroke-dashoffset="calculateOffset(robot.battery)"
                stroke-linecap="round"
              />
              <text x="25" y="30" text-anchor="middle" :fill="robot.batteryColor" font-size="12" font-weight="600">
                {{ robot.battery }}%
              </text>
            </svg>
          </div>
        </div>
      </div>
    </div>

    <div>
      <div class="section-title">AI 模型表现</div>
      <div class="ai-performance">
        <div v-for="perf in performance" :key="perf.id" class="perf-item">
          <div class="perf-value" :style="{ color: perf.color }">{{ perf.value }}</div>
          <div class="perf-label">{{ perf.label }}</div>
        </div>
      </div>
      <div class="perf-footer">算法版本：v2.3.7 · 上次更新：2025-11-27 · 灵境万象·行为识别大模型</div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const circumference = 2 * Math.PI * 20

const calculateOffset = (battery) => {
  return circumference - (battery / 100) * circumference
}

const robots = ref([
  {
    id: 1,
    icon: '🤖',
    name: 'Patrol-01',
    status: '在线 · 夜间巡逻',
    battery: 82,
    batteryColor: '#2de1ff',
    batteryBg: 'rgba(45, 225, 255, 0.2)'
  },
  {
    id: 2,
    icon: '🤖',
    name: 'Patrol-03',
    status: '返回充电桩',
    battery: 19,
    batteryColor: '#ffa940',
    batteryBg: 'rgba(255, 169, 64, 0.2)'
  },
  {
    id: 3,
    icon: '🤖',
    name: 'Patrol-07',
    status: '告警处理中',
    battery: 61,
    batteryColor: '#2de1ff',
    batteryBg: 'rgba(45, 225, 255, 0.2)'
  },
  {
    id: 4,
    icon: '🛸',
    name: 'Aerial-01',
    status: '待命 · 风速限制',
    battery: 95,
    batteryColor: '#9c6bff',
    batteryBg: 'rgba(156, 107, 255, 0.2)'
  }
])

const performance = ref([
  { id: 1, value: '98.1%', label: '本周检出率', color: '#35d49a' },
  { id: 2, value: '1.9%', label: '本周误报率', color: '#ffa940' },
  { id: 3, value: '1:42', label: '平均确认时间', color: '#2de1ff' }
])
</script>

<style scoped>
.bottom-bar {
  background: rgba(20, 25, 40, 0.7);
  border-top: 1px solid rgba(45, 225, 255, 0.2);
  padding: 16px 24px;
  display: grid;
  grid-template-columns: 60% 40%;
  gap: 24px;
}

.section-title {
  font-size: 12px;
  color: #7b8794;
  margin-bottom: 12px;
}

.robot-fleet {
  display: flex;
  gap: 12px;
  overflow-x: auto;
}

.robot-item {
  background: rgba(30, 35, 50, 0.6);
  border: 1px solid rgba(156, 107, 255, 0.3);
  padding: 12px 16px;
  border-radius: 8px;
  min-width: 200px;
  display: flex;
  align-items: center;
  gap: 12px;
  transition: all 0.3s;
  cursor: pointer;
}

.robot-item:hover {
  background: rgba(30, 35, 50, 0.8);
  border-color: rgba(156, 107, 255, 0.6);
  transform: translateY(-2px);
}

.robot-icon {
  width: 40px;
  height: 40px;
  background: linear-gradient(135deg, #9c6bff 0%, #2de1ff 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.robot-info {
  flex: 1;
}

.robot-name {
  font-size: 13px;
  font-weight: 600;
  color: #e0e6ed;
}

.robot-status {
  font-size: 11px;
  color: #7b8794;
  margin-top: 2px;
}

.robot-battery {
  width: 50px;
  height: 50px;
  position: relative;
}

.battery-circle {
  transform: rotate(-90deg);
  transform-origin: center;
  transition: stroke-dashoffset 0.5s ease;
}

.ai-performance {
  display: flex;
  gap: 20px;
  align-items: center;
}

.perf-item {
  text-align: center;
  padding: 8px 16px;
  background: rgba(30, 35, 50, 0.6);
  border-radius: 8px;
  transition: all 0.3s;
  cursor: pointer;
}

.perf-item:hover {
  background: rgba(30, 35, 50, 0.8);
  transform: translateY(-2px);
}

.perf-value {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 4px;
}

.perf-label {
  font-size: 11px;
  color: #7b8794;
}

.perf-footer {
  font-size: 10px;
  color: #7b8794;
  text-align: right;
  margin-top: 8px;
}
</style>
