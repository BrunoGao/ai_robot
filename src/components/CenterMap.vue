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
          @click="openRobotInfo(robot)"
        ></div>

        <!-- 机器人信息弹窗 -->
        <transition name="modal">
          <div v-if="showModal" class="modal-overlay" @click="closeModal">
            <div class="modal-content" @click.stop>
              <div class="modal-header">
                <div class="modal-title">
                  <span class="robot-emoji">🤖</span>
                  {{ selectedRobot?.name }}
                </div>
                <button class="modal-close" @click="closeModal">✕</button>
              </div>

              <div class="modal-body">
                <!-- 状态信息 -->
                <div class="info-section">
                  <div class="section-title">实时状态</div>
                  <div class="info-grid">
                    <div class="info-item">
                      <div class="info-label">工作状态</div>
                      <div :class="['info-value', selectedRobot?.statusClass]">
                        {{ selectedRobot?.status }}
                      </div>
                    </div>
                    <div class="info-item">
                      <div class="info-label">电量</div>
                      <div :class="['info-value', selectedRobot?.batteryClass]">
                        {{ selectedRobot?.battery }}%
                      </div>
                    </div>
                    <div class="info-item">
                      <div class="info-label">当前位置</div>
                      <div class="info-value">{{ selectedRobot?.location }}</div>
                    </div>
                    <div class="info-item">
                      <div class="info-label">运行时长</div>
                      <div class="info-value">{{ selectedRobot?.runtime }}</div>
                    </div>
                  </div>
                </div>

                <!-- 任务汇总 -->
                <div class="info-section">
                  <div class="section-title">今日任务汇总</div>
                  <div class="task-stats">
                    <div class="stat-item">
                      <div class="stat-value">{{ selectedRobot?.tasks?.completed }}</div>
                      <div class="stat-label">已完成</div>
                    </div>
                    <div class="stat-item">
                      <div class="stat-value" style="color: #2de1ff;">{{ selectedRobot?.tasks?.processing }}</div>
                      <div class="stat-label">进行中</div>
                    </div>
                    <div class="stat-item">
                      <div class="stat-value" style="color: #ffa940;">{{ selectedRobot?.tasks?.pending }}</div>
                      <div class="stat-label">待处理</div>
                    </div>
                  </div>
                  <div class="progress-bar">
                    <div class="progress-fill" :style="{ width: selectedRobot?.tasks?.completionRate + '%' }"></div>
                  </div>
                  <div class="progress-label">完成率：{{ selectedRobot?.tasks?.completionRate }}%</div>
                </div>

                <!-- 告警汇总 -->
                <div class="info-section">
                  <div class="section-title">今日告警汇总</div>
                  <div class="alert-list">
                    <div v-for="alert in selectedRobot?.alerts" :key="alert.id" :class="['alert-item', alert.level]">
                      <div class="alert-icon">{{ alert.icon }}</div>
                      <div class="alert-content">
                        <div class="alert-type">{{ alert.type }}</div>
                        <div class="alert-time">{{ alert.time }}</div>
                      </div>
                      <div :class="['alert-count', alert.level]">{{ alert.count }}</div>
                    </div>
                  </div>
                </div>

                <!-- 巡检路线 -->
                <div class="info-section">
                  <div class="section-title">巡检路线</div>
                  <div class="route-info">
                    {{ selectedRobot?.route }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </transition>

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
const showModal = ref(false)
const selectedRobot = ref(null)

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
  {
    id: 1,
    name: 'Patrol-01',
    style: 'background: #9c6bff; box-shadow: 0 0 20px #9c6bff; top: 20%; left: 25%; border-color: #9c6bff;',
    status: '正常巡检',
    statusClass: 'status-normal',
    battery: 82,
    batteryClass: 'battery-good',
    location: '中央广场',
    runtime: '5小时32分钟',
    tasks: { completed: 15, processing: 2, pending: 1, completionRate: 83 },
    alerts: [
      { id: 1, icon: '🐶', type: '宠物未拴绳', time: '14:32', count: 3, level: 'low' },
      { id: 2, icon: '🚗', type: '车辆违停', time: '13:15', count: 1, level: 'medium' }
    ],
    route: '中央广场 → 北门步行街 → 东南角广场 → 中央广场'
  },
  {
    id: 2,
    name: 'Patrol-02',
    style: 'background: #2de1ff; box-shadow: 0 0 20px #2de1ff; top: 45%; left: 15%; border-color: #2de1ff; animation-delay: 1s;',
    status: '正常巡检',
    statusClass: 'status-normal',
    battery: 67,
    batteryClass: 'battery-good',
    location: '儿童活动区',
    runtime: '4小时18分钟',
    tasks: { completed: 12, processing: 1, pending: 2, completionRate: 80 },
    alerts: [
      { id: 1, icon: '🐶', type: '宠物未拴绳', time: '15:20', count: 5, level: 'low' },
      { id: 2, icon: '👤', type: '人员滞留', time: '14:45', count: 2, level: 'medium' }
    ],
    route: '儿童活动区 → 湖区 → 绿化带 → 儿童活动区'
  },
  {
    id: 3,
    name: 'Patrol-03',
    style: 'background: #35d49a; box-shadow: 0 0 20px #35d49a; top: 60%; right: 30%; border-color: #35d49a; animation-delay: 2s;',
    status: '正常巡检',
    statusClass: 'status-normal',
    battery: 45,
    batteryClass: 'battery-medium',
    location: '东南角广场',
    runtime: '6小时05分钟',
    tasks: { completed: 18, processing: 3, pending: 0, completionRate: 86 },
    alerts: [
      { id: 1, icon: '⚠️', type: '可疑人员', time: '16:10', count: 1, level: 'high' },
      { id: 2, icon: '🐶', type: '宠物未拴绳', time: '15:30', count: 2, level: 'low' }
    ],
    route: '东南角广场 → 西门口 → 中央广场 → 东南角广场'
  },
  {
    id: 4,
    name: 'Patrol-04',
    style: 'background: #ffa940; box-shadow: 0 0 20px #ffa940; top: 30%; right: 20%; border-color: #ffa940; animation-delay: 3s;',
    status: '告警处理中',
    statusClass: 'status-alert',
    battery: 61,
    batteryClass: 'battery-good',
    location: '北门步行街',
    runtime: '3小时42分钟',
    tasks: { completed: 10, processing: 4, pending: 3, completionRate: 59 },
    alerts: [
      { id: 1, icon: '🔥', type: '明火检测', time: '16:55', count: 1, level: 'high' },
      { id: 2, icon: '🚗', type: '车辆违停', time: '16:20', count: 2, level: 'medium' }
    ],
    route: '北门步行街 → 停车场 B1 → 北门步行街'
  },
  {
    id: 5,
    name: 'Patrol-05',
    style: 'background: #ff6b9d; box-shadow: 0 0 20px #ff6b9d; top: 15%; left: 40%; border-color: #ff6b9d; animation-delay: 1.5s;',
    status: '正常巡检',
    statusClass: 'status-normal',
    battery: 88,
    batteryClass: 'battery-good',
    location: '中央广场',
    runtime: '2小时15分钟',
    tasks: { completed: 8, processing: 1, pending: 0, completionRate: 89 },
    alerts: [
      { id: 1, icon: '🐶', type: '宠物未拴绳', time: '16:40', count: 1, level: 'low' }
    ],
    route: '中央广场 → 东区 → 南区 → 中央广场'
  },
  {
    id: 6,
    name: 'Patrol-06',
    style: 'background: #64b5f6; box-shadow: 0 0 20px #64b5f6; top: 55%; left: 45%; border-color: #64b5f6; animation-delay: 2.5s;',
    status: '充电中',
    statusClass: 'status-charging',
    battery: 18,
    batteryClass: 'battery-low',
    location: '充电站A',
    runtime: '7小时20分钟',
    tasks: { completed: 22, processing: 0, pending: 0, completionRate: 100 },
    alerts: [
      { id: 1, icon: '🚗', type: '车辆违停', time: '15:55', count: 3, level: 'medium' },
      { id: 2, icon: '👤', type: '人员聚集', time: '14:30', count: 2, level: 'medium' }
    ],
    route: '全区域覆盖巡检'
  },
  {
    id: 7,
    name: 'Patrol-07',
    style: 'background: #ff8a65; box-shadow: 0 0 20px #ff8a65; bottom: 25%; left: 35%; border-color: #ff8a65; animation-delay: 3.5s;',
    status: '告警处理中',
    statusClass: 'status-alert',
    battery: 52,
    batteryClass: 'battery-medium',
    location: '地下停车场 B2',
    runtime: '4小时55分钟',
    tasks: { completed: 14, processing: 5, pending: 2, completionRate: 67 },
    alerts: [
      { id: 1, icon: '⚠️', type: '斗殴疑似', time: '17:02', count: 1, level: 'high' },
      { id: 2, icon: '🔥', type: '明火检测', time: '16:45', count: 1, level: 'high' },
      { id: 3, icon: '🚗', type: '车辆违停', time: '16:10', count: 4, level: 'medium' }
    ],
    route: '地下停车场 B1/B2 专项巡检'
  },
  {
    id: 8,
    name: 'Patrol-08',
    style: 'background: #81c784; box-shadow: 0 0 20px #81c784; top: 70%; right: 15%; border-color: #81c784; animation-delay: 4s;',
    status: '正常巡检',
    statusClass: 'status-normal',
    battery: 73,
    batteryClass: 'battery-good',
    location: '东南角广场',
    runtime: '3小时30分钟',
    tasks: { completed: 11, processing: 2, pending: 1, completionRate: 79 },
    alerts: [
      { id: 1, icon: '🐶', type: '宠物未拴绳', time: '16:50', count: 2, level: 'low' }
    ],
    route: '东南角广场 → 南门 → 西门 → 东南角广场'
  }
]

const openRobotInfo = (robot) => {
  selectedRobot.value = robot
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
  setTimeout(() => {
    selectedRobot.value = null
  }, 300)
}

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

/* 模态框样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(5px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: linear-gradient(135deg, rgba(20, 25, 40, 0.95) 0%, rgba(30, 35, 50, 0.95) 100%);
  border: 1px solid rgba(45, 225, 255, 0.3);
  border-radius: 16px;
  width: 600px;
  max-height: 80vh;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5), 0 0 40px rgba(45, 225, 255, 0.2);
}

.modal-header {
  padding: 20px 24px;
  border-bottom: 1px solid rgba(45, 225, 255, 0.2);
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: rgba(45, 225, 255, 0.05);
}

.modal-title {
  font-size: 20px;
  font-weight: 600;
  color: #e0e6ed;
  display: flex;
  align-items: center;
  gap: 12px;
}

.robot-emoji {
  font-size: 28px;
}

.modal-close {
  background: rgba(255, 107, 61, 0.2);
  border: 1px solid rgba(255, 107, 61, 0.3);
  width: 32px;
  height: 32px;
  border-radius: 50%;
  color: #ff6b3d;
  font-size: 18px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.modal-close:hover {
  background: rgba(255, 107, 61, 0.4);
  transform: rotate(90deg);
}

.modal-body {
  padding: 24px;
  max-height: calc(80vh - 80px);
  overflow-y: auto;
}

.info-section {
  margin-bottom: 24px;
}

.info-section:last-child {
  margin-bottom: 0;
}

.section-title {
  font-size: 14px;
  font-weight: 600;
  color: #2de1ff;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(45, 225, 255, 0.2);
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.info-item {
  background: rgba(30, 35, 50, 0.6);
  padding: 12px;
  border-radius: 8px;
  border: 1px solid rgba(45, 225, 255, 0.1);
}

.info-label {
  font-size: 11px;
  color: #7b8794;
  margin-bottom: 6px;
}

.info-value {
  font-size: 16px;
  font-weight: 600;
  color: #e0e6ed;
}

.info-value.status-normal {
  color: #35d49a;
}

.info-value.status-alert {
  color: #ff6b3d;
}

.info-value.status-charging {
  color: #ffa940;
}

.info-value.battery-good {
  color: #35d49a;
}

.info-value.battery-medium {
  color: #ffa940;
}

.info-value.battery-low {
  color: #ff6b3d;
}

.task-stats {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
}

.stat-item {
  flex: 1;
  text-align: center;
  background: rgba(30, 35, 50, 0.6);
  padding: 16px 12px;
  border-radius: 8px;
  border: 1px solid rgba(45, 225, 255, 0.1);
}

.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: #35d49a;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 11px;
  color: #7b8794;
}

.progress-bar {
  height: 8px;
  background: rgba(30, 35, 50, 0.6);
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 8px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #35d49a 0%, #2de1ff 100%);
  border-radius: 4px;
  transition: width 0.5s ease;
}

.progress-label {
  font-size: 11px;
  color: #7b8794;
  text-align: right;
}

.alert-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.alert-item {
  display: flex;
  align-items: center;
  gap: 12px;
  background: rgba(30, 35, 50, 0.6);
  padding: 12px;
  border-radius: 8px;
  border-left: 3px solid;
  transition: all 0.3s;
}

.alert-item:hover {
  background: rgba(30, 35, 50, 0.8);
  transform: translateX(4px);
}

.alert-item.high {
  border-color: #ff6b3d;
}

.alert-item.medium {
  border-color: #ffa940;
}

.alert-item.low {
  border-color: #2de1ff;
}

.alert-icon {
  font-size: 24px;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(45, 225, 255, 0.1);
  border-radius: 8px;
}

.alert-content {
  flex: 1;
}

.alert-type {
  font-size: 13px;
  font-weight: 600;
  color: #e0e6ed;
  margin-bottom: 2px;
}

.alert-time {
  font-size: 11px;
  color: #7b8794;
}

.alert-count {
  font-size: 20px;
  font-weight: 700;
  padding: 4px 12px;
  border-radius: 12px;
}

.alert-count.high {
  color: #ff6b3d;
  background: rgba(255, 107, 61, 0.2);
}

.alert-count.medium {
  color: #ffa940;
  background: rgba(255, 169, 64, 0.2);
}

.alert-count.low {
  color: #2de1ff;
  background: rgba(45, 225, 255, 0.2);
}

.route-info {
  background: rgba(30, 35, 50, 0.6);
  padding: 12px;
  border-radius: 8px;
  font-size: 13px;
  color: #e0e6ed;
  line-height: 1.6;
  border: 1px solid rgba(45, 225, 255, 0.1);
}

/* 模态框动画 */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: transform 0.3s ease;
}

.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  transform: scale(0.9) translateY(-20px);
}
</style>
