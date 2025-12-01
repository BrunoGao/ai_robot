<template>
  <div class="kpi-bars">
    <div class="kpi-bar high" :style="{ height: (data[0] / total * 100) + '%' }"></div>
    <div class="kpi-bar medium" :style="{ height: (data[1] / total * 100) + '%' }"></div>
    <div class="kpi-bar low" :style="{ height: (data[2] / total * 100) + '%' }"></div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  data: {
    type: Array,
    required: true
  }
})

const total = computed(() => props.data.reduce((a, b) => a + b, 0))
</script>

<style scoped>
.kpi-bars {
  display: flex;
  gap: 4px;
  height: 100%;
  align-items: flex-end;
  padding: 4px;
}

.kpi-bar {
  flex: 1;
  border-radius: 2px;
  transition: all 0.3s;
}

.kpi-bar.high {
  background: linear-gradient(180deg, #ff6b3d 0%, rgba(255, 107, 61, 0.3) 100%);
}

.kpi-bar.medium {
  background: linear-gradient(180deg, #ffa940 0%, rgba(255, 169, 64, 0.3) 100%);
}

.kpi-bar.low {
  background: linear-gradient(180deg, #35d49a 0%, rgba(53, 212, 154, 0.3) 100%);
}

.kpi-bar:hover {
  transform: scaleY(1.05);
}
</style>
