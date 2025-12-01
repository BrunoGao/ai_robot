<template>
  <svg width="100%" height="40" style="overflow: visible;">
    <polyline
      :points="points"
      fill="none"
      stroke="#2de1ff"
      stroke-width="2"
    />
    <polyline
      :points="fillPoints"
      fill="url(#gradient)"
      opacity="0.3"
    />
    <defs>
      <linearGradient id="gradient" x1="0%" y1="0%" x2="0%" y2="100%">
        <stop offset="0%" style="stop-color:#2de1ff;stop-opacity:0.5" />
        <stop offset="100%" style="stop-color:#2de1ff;stop-opacity:0" />
      </linearGradient>
    </defs>
  </svg>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  data: {
    type: Array,
    required: true
  }
})

const maxValue = computed(() => Math.max(...props.data))
const minValue = computed(() => Math.min(...props.data))

const points = computed(() => {
  const width = 300
  const height = 40
  const step = width / (props.data.length - 1)

  return props.data.map((value, index) => {
    const x = index * step
    const normalized = (value - minValue.value) / (maxValue.value - minValue.value)
    const y = height - (normalized * height * 0.8) - height * 0.1
    return `${x},${y}`
  }).join(' ')
})

const fillPoints = computed(() => {
  const width = 300
  const height = 40
  return `0,${height} ${points.value} ${width},${height}`
})
</script>
