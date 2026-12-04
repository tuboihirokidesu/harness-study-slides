<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const SIZE = 480
const C = SIZE / 2
const INNER_R = 118
const OUTER_R = 200

const place = (labels: string[], r: number, start: number) =>
  labels.map((label, i) => {
    const a = ((start + (360 / labels.length) * i) * Math.PI) / 180
    return { label, i, x: ((C + r * Math.cos(a)) / SIZE) * 100, y: ((C + r * Math.sin(a)) / SIZE) * 100 }
  })

const inner = place(['ツール', 'ループ', 'プロンプト', '文脈の管理'], INNER_R, -90)
const outer = place(['AGENTS.md', 'skills', 'hooks', 'lint', '型', 'テスト', 'CI', '記録'], OUTER_R, -90)
</script>

<template>
  <div class="rings" :class="{ 'show-inner': step >= 1, 'show-outer': step >= 2 }" aria-hidden="true">
    <svg :viewBox="`0 0 ${SIZE} ${SIZE}`" class="rings__svg">
      <g :transform="`rotate(-90 ${C} ${C})`">
        <circle class="band band--outer" :cx="C" :cy="C" :r="OUTER_R" pathLength="1" />
        <circle class="line line--outer" :cx="C" :cy="C" :r="OUTER_R" pathLength="1" />
        <circle class="band band--inner" :cx="C" :cy="C" :r="INNER_R" pathLength="1" />
        <circle class="line line--inner" :cx="C" :cy="C" :r="INNER_R" pathLength="1" />
      </g>
      <circle class="strap" :cx="C" :cy="C" :r="OUTER_R + 26" />
      <g class="core">
        <circle class="core__halo" :cx="C" :cy="C" r="76" />
        <circle class="core__body" :cx="C" :cy="C" r="62" />
        <text class="core__en" :x="C" :y="C - 10" text-anchor="middle">MODEL</text>
        <text class="core__jp" :x="C" :y="C + 22" text-anchor="middle">モデル</text>
      </g>
    </svg>
    <span
      v-for="c in inner"
      :key="c.label"
      class="chip chip--inner"
      :style="{ left: `${c.x}%`, top: `${c.y}%`, '--i': c.i }"
    >{{ c.label }}</span>
    <span
      v-for="c in outer"
      :key="c.label"
      class="chip chip--outer"
      :style="{ left: `${c.x}%`, top: `${c.y}%`, '--i': c.i }"
    >{{ c.label }}</span>
  </div>
</template>

<style scoped>
.rings {
  position: relative;
  width: 440px;
  height: 440px;
  flex: none;
}

.rings__svg {
  width: 100%;
  height: 100%;
  overflow: visible;
}

.band,
.line {
  fill: none;
  stroke-dasharray: 1 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 1.3s var(--ease);
}

.band--outer {
  stroke: var(--accent-wash);
  stroke-width: 52;
}

.line--outer {
  stroke: var(--accent);
  stroke-width: 1.5;
}

.band--inner {
  stroke: var(--wash);
  stroke-width: 40;
}

.line--inner {
  stroke: var(--faint);
  stroke-width: 1.5;
}

.show-inner .band--inner,
.show-inner .line--inner,
.show-outer .band--outer,
.show-outer .line--outer {
  stroke-dashoffset: 0;
}

.strap {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1;
  stroke-dasharray: 2 10;
  opacity: 0;
  transition: opacity 0.8s var(--ease) 0.9s;
  transform-box: view-box;
  transform-origin: 240px 240px;
}

.show-outer .strap {
  opacity: 0.55;
}

.core__halo {
  fill: var(--wash);
}

.core__body {
  fill: var(--ink);
}

.core__en {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.12em;
}

.core__jp {
  fill: var(--paper);
  font-family: var(--font-sans);
  font-size: 22px;
  letter-spacing: -0.02em;
}

.chip {
  position: absolute;
  transform: translate(-50%, -50%) scale(0.92);
  opacity: 0;
  white-space: nowrap;
  border-radius: 999px;
  padding: 5px 12px;
  font-size: 14px;
  line-height: 1.2;
  transition:
    opacity 0.5s var(--ease),
    transform 0.6s var(--ease);
}

.chip--inner {
  color: var(--soft);
  background: var(--paper);
  box-shadow: 0 0 0 1px var(--rule);
  transition-delay: calc(0.5s + var(--i) * 0.08s);
}

.chip--outer {
  color: var(--accent-ink);
  background: var(--surface);
  font-family: var(--font-mono);
  font-size: 13px;
  box-shadow: 0 0 0 1px color-mix(in srgb, var(--accent) 50%, transparent), var(--shadow-surface);
  transition-delay: calc(0.6s + var(--i) * 0.07s);
}

.show-inner .chip--inner,
.show-outer .chip--outer {
  opacity: 1;
  transform: translate(-50%, -50%) scale(1);
}

@media (prefers-reduced-motion: no-preference) {
  .core__halo {
    transform-box: fill-box;
    transform-origin: center;
    animation: breathe 4.8s ease-in-out infinite;
  }

  .show-outer .strap {
    animation: spin 90s linear infinite;
  }
}

@media (prefers-reduced-motion: reduce) {
  .band,
  .line,
  .chip {
    transition: opacity 0.2s linear;
  }
}

@keyframes breathe {
  50% {
    transform: scale(1.08);
  }
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
