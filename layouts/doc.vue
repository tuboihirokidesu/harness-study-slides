<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $frontmatter } = useSlideContext()
const tone = computed(() => ($frontmatter.tone === 'dark' ? 'tone-dark' : ''))
</script>

<template>
  <div lang="ja" class="slidev-layout doc" :class="tone">
    <header v-if="$slots.head" class="doc__head">
      <slot name="head" />
    </header>
    <div class="doc__body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.doc {
  padding: 60px 84px 52px 316px;
  display: flex;
  flex-direction: column;
}

.doc__head {
  margin-bottom: 30px;
}

.doc__body {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
}
</style>
