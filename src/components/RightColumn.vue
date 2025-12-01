<template>
  <div class="right-column">
    <!-- 事件概览 -->
    <div class="card">
      <div class="card-header">
        <div class="card-title">实时事件概览</div>
        <button class="rule-btn">一键派单规则</button>
      </div>
      <div class="event-overview">
        <div v-for="badge in eventBadges" :key="badge.id" :class="['event-badge', badge.type]">
          <div class="count">{{ badge.count }}</div>
          <div class="label">{{ badge.label }}</div>
        </div>
      </div>
    </div>

    <!-- 活动流 -->
    <div class="card" style="flex: 1;">
      <div class="card-header">
        <div class="card-title">实时活动流</div>
        <a href="#" class="view-all">查看全部 →</a>
      </div>

      <div class="activity-stream">
        <div
          v-for="activity in activities"
          :key="activity.id"
          :class="['activity-item', activity.level]"
        >
          <div class="activity-header">
            <div class="activity-title">{{ activity.icon }} {{ activity.level === 'high' ? '高危' : activity.level === 'medium' ? '中危' : '低危' }} · {{ activity.title }}</div>
            <div class="activity-time">{{ activity.time }}</div>
          </div>
          <div>{{ activity.content }}</div>
          <div class="activity-tags">
            <div v-for="tag in activity.tags" :key="tag" class="activity-tag">{{ tag }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 关键画面 -->
    <div class="card">
      <div class="card-title" style="margin-bottom: 12px;">关键摄像头画面</div>
      <div class="camera-grid">
        <div v-for="camera in cameras" :key="camera.id" class="camera-view">
          <div class="camera-overlay">
            <span>{{ camera.name }}</span>
            <div :class="['camera-status', camera.status]"></div>
          </div>
          <div :style="{
            width: '100%',
            height: '100%',
            background: camera.bgGradient,
            display: 'flex',
            alignItems: 'center',
            justifyContent: 'center',
            color: camera.iconColor,
            fontSize: '32px'
          }">
            {{ camera.icon }}
          </div>
          <div class="camera-footer">{{ camera.detection }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const eventBadges = ref([
  { id: 1, type: 'high', count: 3, label: '高危事件' },
  { id: 2, type: 'medium', count: 4, label: '处理中' },
  { id: 3, type: 'low', count: 2, label: '待派单' }
])

const activities = ref([
  {
    id: 1,
    level: 'high',
    icon: '⚠️',
    title: '斗殴疑似',
    time: '19:21',
    content: 'Patrol-07 在 东南角广场 检测到多人激烈肢体动作，AI 置信度 88%，已推送监控室复核。',
    tags: ['来源：机器人视觉', '已派单：保安-张伟']
  },
  {
    id: 2,
    level: 'high',
    icon: '🔥',
    title: '明火',
    time: '19:18',
    content: '摄像头 #B2-14 在 地下停车场 B2 区 检测到火焰图像 3s+，自动联动广播提醒。',
    tags: ['来源：固定摄像头', '状态：确认中']
  },
  {
    id: 3,
    level: 'low',
    icon: '🐶',
    title: '宠物未拴绳',
    time: '19:15',
    content: 'Patrol-03 在 儿童活动区 检测到宠物未拴绳，已记录 3 次类似事件。',
    tags: ['来源：机器人视觉', '趋势：频发区域']
  },
  {
    id: 4,
    level: 'medium',
    icon: '👤',
    title: '陌生人徘徊',
    time: '19:09',
    content: 'AI 在 西门口 检测到陌生人徘徊 12 分钟，轨迹异常，已建议保安巡查。',
    tags: ['来源：人群轨迹分析', '决策：AI 生成']
  },
  {
    id: 5,
    level: 'medium',
    icon: '🚗',
    title: '车辆违停',
    time: '19:05',
    content: '摄像头 #A3-08 检测到消防通道有车辆停放超过 15 分钟。',
    tags: ['来源：固定摄像头', '已通知：物业管理']
  }
])

const cameras = ref([
  {
    id: 1,
    name: 'Cam #B2-14',
    status: 'alert',
    icon: '🔥',
    iconColor: '#ff6b3d',
    bgGradient: 'linear-gradient(135deg, rgba(255, 107, 61, 0.2), rgba(10, 15, 25, 0.9))',
    detection: '当前检测：疑似明火'
  },
  {
    id: 2,
    name: 'Patrol-07',
    status: 'alert',
    icon: '⚠️',
    iconColor: '#ff6b3d',
    bgGradient: 'linear-gradient(135deg, rgba(255, 107, 61, 0.2), rgba(10, 15, 25, 0.9))',
    detection: '当前检测：人群聚集 · 7 人'
  },
  {
    id: 3,
    name: 'Patrol-03',
    status: 'warning',
    icon: '🐶',
    iconColor: '#35d49a',
    bgGradient: 'linear-gradient(135deg, rgba(53, 212, 154, 0.2), rgba(10, 15, 25, 0.9))',
    detection: '当前检测：宠物 1 / 未拴绳'
  },
  {
    id: 4,
    name: 'Cam #A3-08',
    status: 'warning',
    icon: '🚗',
    iconColor: '#2de1ff',
    bgGradient: 'linear-gradient(135deg, rgba(45, 225, 255, 0.2), rgba(10, 15, 25, 0.9))',
    detection: '当前检测：车辆违停 · 2 辆'
  }
])
</script>

<style scoped>
.right-column {
  display: flex;
  flex-direction: column;
  gap: 16px;
  overflow-y: auto;
}

.card {
  background: rgba(20, 25, 40, 0.7);
  border: 1px solid rgba(45, 225, 255, 0.2);
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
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

.rule-btn {
  background: rgba(45, 225, 255, 0.1);
  border: 1px solid rgba(45, 225, 255, 0.3);
  padding: 4px 12px;
  border-radius: 6px;
  color: #2de1ff;
  font-size: 11px;
  cursor: pointer;
  transition: all 0.3s;
}

.rule-btn:hover {
  background: rgba(45, 225, 255, 0.2);
}

.event-overview {
  display: flex;
  gap: 12px;
}

.event-badge {
  flex: 1;
  background: rgba(30, 35, 50, 0.6);
  padding: 12px;
  border-radius: 8px;
  text-align: center;
  transition: all 0.3s;
  cursor: pointer;
}

.event-badge:hover {
  background: rgba(30, 35, 50, 0.8);
  transform: translateY(-2px);
}

.event-badge .count {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 4px;
}

.event-badge .label {
  font-size: 11px;
  color: #7b8794;
}

.event-badge.high .count { color: #ff6b3d; }
.event-badge.medium .count { color: #ffa940; }
.event-badge.low .count { color: #2de1ff; }

.activity-stream {
  max-height: 100%;
  overflow-y: auto;
}

.activity-item {
  background: rgba(30, 35, 50, 0.6);
  border-left: 3px solid;
  padding: 12px;
  margin-bottom: 12px;
  border-radius: 6px;
  font-size: 12px;
  transition: all 0.3s;
  cursor: pointer;
}

.activity-item:hover {
  background: rgba(30, 35, 50, 0.8);
  transform: translateX(4px);
}

.activity-item.high { border-color: #ff6b3d; }
.activity-item.medium { border-color: #ffa940; }
.activity-item.low { border-color: #2de1ff; }

.activity-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.activity-title {
  font-weight: 600;
  font-size: 13px;
}

.activity-time {
  color: #7b8794;
  font-size: 11px;
}

.activity-tags {
  display: flex;
  gap: 8px;
  margin-top: 8px;
  flex-wrap: wrap;
}

.activity-tag {
  background: rgba(45, 225, 255, 0.1);
  border: 1px solid rgba(45, 225, 255, 0.3);
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 10px;
  color: #2de1ff;
}

.view-all {
  font-size: 11px;
  color: #2de1ff;
  text-decoration: none;
  transition: all 0.3s;
}

.view-all:hover {
  color: #9c6bff;
}

.camera-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.camera-view {
  aspect-ratio: 16/9;
  background: rgba(10, 15, 25, 0.8);
  border: 1px solid rgba(45, 225, 255, 0.2);
  border-radius: 8px;
  position: relative;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s;
}

.camera-view:hover {
  border-color: #2de1ff;
  transform: scale(1.02);
}

.camera-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  padding: 8px;
  background: linear-gradient(180deg, rgba(0, 0, 0, 0.8) 0%, transparent 100%);
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11px;
  z-index: 1;
}

.camera-status {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.camera-status.ok { background: #35d49a; box-shadow: 0 0 8px #35d49a; }
.camera-status.warning { background: #ffa940; box-shadow: 0 0 8px #ffa940; }
.camera-status.alert { background: #ff6b3d; box-shadow: 0 0 8px #ff6b3d; animation: pulse 1s infinite; }

.camera-footer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 8px;
  background: linear-gradient(0deg, rgba(0, 0, 0, 0.8) 0%, transparent 100%);
  font-size: 11px;
  color: #2de1ff;
  z-index: 1;
}
</style>
