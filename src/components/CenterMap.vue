<template>
  <div class="center-column">
    <div class="map-container">
      <div class="card-header">
        <div class="card-title">园区态势地图 · 实时巡检</div>
        <div class="map-controls">
          <button
            v-for="control in controls"
            :key="control.id"
            :class="['map-control-btn', { active: activeControl === control.id }]"
            @click="activeControl = control.id"
          >
            {{ control.label }}
          </button>
        </div>
      </div>

      <div class="map-canvas">
        <div class="grid-bg"></div>

        <!-- 区域标注 -->
        <div
          v-for="area in areas"
          :key="area.id"
          class="map-area"
          :style="area.style"
        >
          {{ area.name }}
        </div>

        <!-- 机器人标记 -->
        <div
          v-for="robot in robots"
          :key="robot.id"
          class="robot-marker"
          :style="robot.style"
        ></div>

        <!-- 告警标记 -->
        <div
          v-for="alert in alerts"
          :key="alert.id"
          class="alert-marker"
          :style="alert.style"
        ></div>

        <!-- 图例 -->
        <div class="map-legend">
          <div style="font-weight: 600; margin-bottom: 8px;">图例</div>
          <div v-for="legend in legends" :key="legend.id" class="legend-item">
            <div class="legend-icon" :style="{ background: legend.color }"></div>
            <span>{{ legend.label }}</span>
          </div>
        </div>
      </div>

      <!-- AI 风险预测 -->
      <div class="risk-prediction">
        <div style="font-weight: 600; margin-bottom: 8px;">
          🎯 AI 风险预测（未来 30 分钟）
        </div>
        <div>地下停车场 B2 · 儿童活动区 · 西门口人行道 风险指数升高</div>
        <div class="risk-tags">
          <div v-for="risk in risks" :key="risk.id" class="risk-tag">
            {{ risk.label }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const activeControl = ref(1)

const controls = [
  { id: 1, label: '全部' },
  { id: 2, label: '机器人轨迹' },
  { id: 3, label: '告警热力' },
  { id: 4, label: '摄像头视野' }
]

const areas = [
  { id: 1, name: '中央广场', style: 'top: 10%; left: 15%; width: 25%; height: 20%;' },
  { id: 2, name: '儿童活动区', style: 'top: 35%; left: 5%; width: 20%; height: 25%;' },
  { id: 3, name: '北门步行街', style: 'top: 10%; right: 10%; width: 28%; height: 15%;' },
  { id: 4, name: '地下停车场 B2', style: 'bottom: 15%; left: 20%; width: 30%; height: 20%;' },
  { id: 5, name: '东南角广场', style: 'top: 40%; right: 15%; width: 22%; height: 25%;' }
]

const robots = [
  { id: 1, style: 'background: #9c6bff; box-shadow: 0 0 20px #9c6bff; top: 20%; left: 25%; border-color: #9c6bff;' },
  { id: 2, style: 'background: #2de1ff; box-shadow: 0 0 20px #2de1ff; top: 45%; left: 15%; border-color: #2de1ff; animation-delay: 1s;' },
  { id: 3, style: 'background: #35d49a; box-shadow: 0 0 20px #35d49a; top: 60%; right: 30%; border-color: #35d49a; animation-delay: 2s;' },
  { id: 4, style: 'background: #ffa940; box-shadow: 0 0 20px #ffa940; top: 30%; right: 20%; border-color: #ffa940; animation-delay: 3s;' }
]

const alerts = [
  { id: 1, style: 'background: #ff6b3d; box-shadow: 0 0 15px #ff6b3d; top: 50%; right: 20%;' },
  { id: 2, style: 'background: #ff6b3d; box-shadow: 0 0 15px #ff6b3d; bottom: 20%; left: 30%;' },
  { id: 3, style: 'background: #ffa940; box-shadow: 0 0 15px #ffa940; top: 40%; left: 10%;' },
  { id: 4, style: 'background: #2de1ff; box-shadow: 0 0 15px #2de1ff; top: 15%; left: 20%;' }
]

const legends = [
  { id: 1, color: '#ff6b3d', label: '斗殴/明火' },
  { id: 2, color: '#ffa940', label: '滞留/陌生人' },
  { id: 3, color: '#35d49a', label: '宠物未拴绳' },
  { id: 4, color: '#2de1ff', label: '车辆违停' },
  { id: 5, color: '#9c6bff', label: '巡检机器人' }
]

const risks = [
  { id: 1, label: 'B2 停车场 · 风险 78/100' },
  { id: 2, label: '儿童区 · 风险 69/100' },
  { id: 3, label: '西门口 · 风险 63/100' }
]
</script>

<style scoped>
.center-column {
  display: flex;
  flex-direction: column;
}

.map-container {
  flex: 1;
  background: rgba(20, 25, 40, 0.7);
  border: 1px solid rgba(45, 225, 255, 0.2);
  border-radius: 12px;
  padding: 20px;
  position: relative;
  overflow: hidden;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.card-title {
  font-size: 16px;
  font-weight: 600;
  color: #e0e6ed;
}

.map-controls {
  display: flex;
  gap: 12px;
}

.map-control-btn {
  background: rgba(45, 225, 255, 0.1);
  border: 1px solid rgba(45, 225, 255, 0.3);
  padding: 6px 16px;
  border-radius: 6px;
  color: #2de1ff;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.3s;
}

.map-control-btn:hover {
  background: rgba(45, 225, 255, 0.2);
}

.map-control-btn.active {
  background: rgba(45, 225, 255, 0.3);
  border-color: #2de1ff;
}

.map-canvas {
  width: 100%;
  height: calc(100% - 120px);
  background: rgba(10, 15, 25, 0.8);
  border-radius: 8px;
  position: relative;
  overflow: hidden;
}

.grid-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image:
    linear-gradient(rgba(45, 225, 255, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(45, 225, 255, 0.05) 1px, transparent 1px);
  background-size: 50px 50px;
  pointer-events: none;
}

.map-area {
  position: absolute;
  border: 1px dashed rgba(45, 225, 255, 0.3);
  border-radius: 4px;
  color: #7b8794;
  font-size: 11px;
  padding: 4px 8px;
  transition: all 0.3s;
}

.map-area:hover {
  border-color: rgba(45, 225, 255, 0.6);
  background: rgba(45, 225, 255, 0.05);
  color: #2de1ff;
}

.robot-marker {
  position: absolute;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  animation: robotMove 8s infinite ease-in-out;
  cursor: pointer;
  transition: all 0.3s;
}

.robot-marker:hover {
  transform: scale(1.3);
}

.robot-marker::after {
  content: '';
  position: absolute;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 2px solid;
  border-color: inherit;
  top: -10px;
  left: -10px;
  opacity: 0.3;
  animation: ripple 2s infinite;
}

.alert-marker {
  position: absolute;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  animation: alertBlink 1.5s infinite;
  cursor: pointer;
  transition: all 0.3s;
}

.alert-marker:hover {
  transform: scale(1.5);
}

.map-legend {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: rgba(10, 15, 25, 0.9);
  border: 1px solid rgba(45, 225, 255, 0.2);
  border-radius: 8px;
  padding: 12px;
  font-size: 11px;
  z-index: 10;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.legend-item:hover {
  transform: translateX(4px);
  color: #2de1ff;
}

.legend-item:last-child {
  margin-bottom: 0;
}

.legend-icon {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.risk-prediction {
  background: rgba(255, 107, 61, 0.1);
  border: 1px solid rgba(255, 107, 61, 0.3);
  border-radius: 8px;
  padding: 12px;
  margin-top: 16px;
  font-size: 12px;
}

.risk-tags {
  display: flex;
  gap: 8px;
  margin-top: 8px;
  flex-wrap: wrap;
}

.risk-tag {
  background: rgba(255, 107, 61, 0.2);
  border: 1px solid #ff6b3d;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 11px;
  color: #ff6b3d;
  transition: all 0.3s;
  cursor: pointer;
}

.risk-tag:hover {
  background: rgba(255, 107, 61, 0.3);
  transform: translateY(-2px);
}
</style>
