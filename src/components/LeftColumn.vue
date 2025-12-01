<template>
  <div class="left-column">
    <!-- AI 洞察 -->
    <div class="card">
      <div class="card-header">
        <div class="card-title">AI 巡检洞察</div>
        <div class="live-badge">实时 · LIVE</div>
      </div>

      <div v-for="insight in insights" :key="insight.id" :class="['insight-item', insight.type]">
        <div class="insight-header">
          <span class="insight-type">{{ insight.icon }} {{ insight.title }}</span>
          <span class="insight-time">{{ insight.time }}</span>
        </div>
        <div>{{ insight.content }}</div>
      </div>
    </div>

    <!-- KPI 指标 -->
    <div class="card">
      <div class="card-title" style="margin-bottom: 16px;">核心指标</div>

      <div v-for="kpi in kpis" :key="kpi.id" class="kpi-card">
        <div class="kpi-header">{{ kpi.title }}</div>
        <div class="kpi-value">{{ kpi.value }}</div>
        <div class="kpi-change">{{ kpi.change }}</div>
        <div class="kpi-chart">
          <component :is="kpi.chartComponent" :data="kpi.chartData" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import KpiBarChart from './charts/KpiBarChart.vue'
import KpiStackedBar from './charts/KpiStackedBar.vue'
import KpiDots from './charts/KpiDots.vue'
import KpiLineChart from './charts/KpiLineChart.vue'

const insights = ref([
  {
    id: 1,
    type: 'danger',
    icon: '⚠️',
    title: '异常聚集',
    time: '5 分钟前',
    content: '东南角广场 19:20 起检测到 5+ 人员长时间滞留，含 2 名陌生人，建议保安前往查看。'
  },
  {
    id: 2,
    type: 'danger',
    icon: '🔥',
    title: '安全风险',
    time: '12 分钟前',
    content: '地下停车场 B2 出现疑似明火画面，AI 置信度 92%，已自动通知值班室。'
  },
  {
    id: 3,
    type: 'warning',
    icon: '🐶',
    title: '宠物管理',
    time: '32 分钟前',
    content: '今天已有 7 次宠物未拴绳事件，集中出现在儿童活动区周边。'
  },
  {
    id: 4,
    type: 'info',
    icon: '🤖',
    title: '巡检优化',
    time: '45 分钟前',
    content: 'Patrol-07 号机器人电量消耗偏高，建议调整其路线，移交部分区域给 Patrol-03。'
  }
])

const kpis = ref([
  {
    id: 1,
    title: '巡检覆盖率',
    value: '96.4%',
    change: '▲ 较昨日 +3.2%',
    chartComponent: KpiBarChart,
    chartData: [75, 82, 78, 88, 85, 92, 96]
  },
  {
    id: 2,
    title: '异常事件总数',
    value: '37',
    change: '高危 3 · 中危 11 · 低危 23',
    chartComponent: KpiStackedBar,
    chartData: [3, 11, 23]
  },
  {
    id: 3,
    title: '机器人健康度',
    value: '89%',
    change: '在线 12 · 充电中 3 · 维护 1',
    chartComponent: KpiDots,
    chartData: { online: 12, charging: 3, maintenance: 1 }
  },
  {
    id: 4,
    title: 'AI 检测准确率',
    value: '97.3%',
    change: '误报率 2.1% · 漏报估计 0.6%',
    chartComponent: KpiLineChart,
    chartData: [93, 94, 95, 96, 96.5, 97, 97.3]
  }
])
</script>

<style scoped>
.left-column {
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

.live-badge {
  background: rgba(53, 212, 154, 0.2);
  border: 1px solid #35d49a;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 11px;
  color: #35d49a;
  display: flex;
  align-items: center;
  gap: 6px;
}

.live-badge::before {
  content: '';
  width: 6px;
  height: 6px;
  background: #35d49a;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

.insight-item {
  background: rgba(30, 35, 50, 0.6);
  border-left: 3px solid;
  padding: 12px;
  margin-bottom: 12px;
  border-radius: 6px;
  font-size: 13px;
  line-height: 1.6;
  transition: all 0.3s;
}

.insight-item:hover {
  background: rgba(30, 35, 50, 0.8);
  transform: translateX(4px);
}

.insight-item.danger { border-color: #ff6b3d; }
.insight-item.warning { border-color: #ffa940; }
.insight-item.info { border-color: #2de1ff; }

.insight-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.insight-type {
  font-weight: 600;
  font-size: 12px;
}

.insight-time {
  font-size: 11px;
  color: #7b8794;
}

.kpi-card {
  background: rgba(30, 35, 50, 0.6);
  padding: 16px;
  border-radius: 8px;
  margin-bottom: 12px;
  transition: all 0.3s;
}

.kpi-card:hover {
  background: rgba(30, 35, 50, 0.8);
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.kpi-header {
  font-size: 12px;
  color: #7b8794;
  margin-bottom: 8px;
}

.kpi-value {
  font-size: 32px;
  font-weight: 700;
  background: linear-gradient(90deg, #2de1ff 0%, #9c6bff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 8px;
}

.kpi-change {
  font-size: 11px;
  color: #35d49a;
  margin-bottom: 12px;
}

.kpi-chart {
  height: 40px;
  background: rgba(45, 225, 255, 0.1);
  border-radius: 4px;
  position: relative;
  overflow: hidden;
}
</style>
