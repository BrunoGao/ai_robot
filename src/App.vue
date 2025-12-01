<template>
  <div class="dashboard">
    <TopNav />
    <div class="main-container">
      <LeftColumn />
      <CenterMap />
      <RightColumn />
    </div>
    <BottomBar />
  </div>
</template>

<script setup>
import TopNav from './components/TopNav.vue'
import LeftColumn from './components/LeftColumn.vue'
import CenterMap from './components/CenterMap.vue'
import RightColumn from './components/RightColumn.vue'
import BottomBar from './components/BottomBar.vue'
</script>

<style scoped>
.dashboard {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-container {
  display: grid;
  grid-template-columns: 23% 47% 30%;
  gap: 20px;
  padding: 20px;
  height: calc(100vh - 140px);
  overflow: hidden;
}
</style>
