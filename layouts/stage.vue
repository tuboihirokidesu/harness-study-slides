<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $frontmatter } = useSlideContext()
const tone = computed(() => ($frontmatter.tone === 'dark' ? 'tone-dark' : ''))
</script>

<template>
  <div lang="ja" class="slidev-layout stage" :class="tone">
    <slot />
  </div>
</template>

<style scoped>
.stage {
  padding: 72px 96px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
</style>
