<template>
  <div class="dots-container">
    <div v-for="i in data.online" :key="'online-' + i" class="dot online"></div>
    <div v-for="i in data.charging" :key="'charging-' + i" class="dot charging"></div>
    <div v-for="i in data.maintenance" :key="'maintenance-' + i" class="dot maintenance"></div>
  </div>
</template>

<script setup>
defineProps({
  data: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.dots-container {
  display: flex;
  gap: 4px;
  align-items: center;
  padding: 8px;
  flex-wrap: wrap;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  transition: all 0.3s;
}

.dot:hover {
  transform: scale(1.3);
}

.dot.online {
  background: #35d49a;
  box-shadow: 0 0 8px rgba(53, 212, 154, 0.5);
}

.dot.charging {
  background: #ffa940;
  box-shadow: 0 0 8px rgba(255, 169, 64, 0.5);
}

.dot.maintenance {
  background: #ff6b3d;
  box-shadow: 0 0 8px rgba(255, 107, 61, 0.5);
}
</style>
