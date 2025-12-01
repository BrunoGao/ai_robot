<template>
  <div class="kpi-bars">
    <div v-for="(value, index) in data" :key="index" class="kpi-bar" :style="{ height: value + '%' }"></div>
  </div>
</template>

<script setup>
defineProps({
  data: {
    type: Array,
    required: true
  }
})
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
  background: linear-gradient(180deg, #2de1ff 0%, rgba(45, 225, 255, 0.3) 100%);
  border-radius: 2px;
  transition: all 0.3s;
}

.kpi-bar:hover {
  background: linear-gradient(180deg, #2de1ff 0%, rgba(45, 225, 255, 0.5) 100%);
}
</style>
