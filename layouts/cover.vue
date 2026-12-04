<script setup lang="ts">
import Mark from '../components/Mark.vue'
import LayerStack from '../components/LayerStack.vue'
</script>

<template>
  <div lang="ja" class="slidev-layout cover">
    <div class="cover__grid" aria-hidden="true" />
    <div class="cover__text">
      <div class="cover__brand">
        <Mark :size="48" />
        <span class="eyebrow">A0005 AI Workspace · 勉強会</span>
      </div>
      <div class="cover__title">
        <slot />
      </div>
      <div class="cover__meta">
        <slot name="meta" />
      </div>
    </div>
    <div class="cover__art">
      <LayerStack />
    </div>
  </div>
</template>

<style scoped>
.cover {
  display: grid;
  grid-template-columns: 1fr 520px;
  align-items: center;
  padding: 0 56px 0 96px;
}

.cover__grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(var(--rule) 1px, transparent 1px),
    linear-gradient(90deg, var(--rule) 1px, transparent 1px);
  background-size: 48px 48px;
  mask-image: radial-gradient(ellipse 60% 70% at 78% 55%, #000 0%, transparent 75%);
  opacity: 0.55;
}

.cover__text {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 64px 0 60px;
}

.cover__brand {
  display: flex;
  align-items: center;
  gap: 16px;
}

.cover__title {
  margin-top: auto;
  margin-bottom: auto;
}

.cover__title :deep(h1) {
  font-size: 76px;
  line-height: 1.12;
  letter-spacing: -0.035em;
}

.cover__title :deep(p) {
  margin-top: 28px;
  font-size: 22px;
  line-height: 1.6;
  color: var(--muted);
  max-width: 560px;
}

.cover__meta {
  display: flex;
  align-items: center;
  gap: 14px;
  font-size: 14px;
  color: var(--muted);
}

.cover__meta :deep(p) {
  font-size: 14px;
  display: flex;
  gap: 14px;
}

.cover__meta :deep(span + span)::before {
  content: '';
  display: inline-block;
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: var(--faint);
  vertical-align: middle;
  margin-right: 14px;
}

.cover__art {
  position: relative;
}
</style>
