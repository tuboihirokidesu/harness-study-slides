<script setup lang="ts">
import { ref } from 'vue'
import { onSlideEnter } from '@slidev/client'

const props = withDefaults(defineProps<{ from?: number; to: number; duration?: number; prefix?: string }>(), {
  from: 0,
  duration: 1400,
  prefix: '',
})

const value = ref(props.to)

const run = () => {
  const start = performance.now()
  const step = (now: number) => {
    const t = Math.min(1, (now - start) / props.duration)
    const eased = 1 - Math.pow(1 - t, 4)
    value.value = Math.round(props.from + (props.to - props.from) * eased)
    if (t < 1) requestAnimationFrame(step)
  }
  value.value = props.from
  requestAnimationFrame(step)
}

onSlideEnter(() => run())
</script>

<template>
  <span class="num">{{ prefix }}{{ value }}</span>
</template>
