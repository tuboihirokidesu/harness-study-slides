<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const LANE = 'M30 160 L430 160'
const fences = [64, 104, 144, 184, 224, 264].map((w, i) => ({ i, w, h: Math.round(w * 0.58) }))
</script>

<template>
  <div class="fm">
    <figure class="fm__panel" :class="{ on: step >= 1 }">
      <svg viewBox="0 0 460 236" aria-hidden="true">
        <rect x="150" y="18" width="160" height="44" rx="8" class="box" />
        <text x="174" y="45" class="t-mono">hook.sh</text>
        <g class="crash">
          <circle cx="286" cy="40" r="11" class="crash__body" />
          <path d="M281 35 L291 45 M291 35 L281 45" class="crash__x" />
        </g>
        <path d="M230 62 L230 92" class="wire wire--soft" />
        <path :d="LANE" class="wire" />
        <rect x="223" y="96" width="14" height="128" rx="7" class="ghost" />
        <circle r="7" class="dot" opacity="0">
          <animateMotion :path="LANE" dur="3.2s" repeatCount="indefinite" />
          <animate attributeName="opacity" dur="3.2s" repeatCount="indefinite" keyTimes="0;0.08;0.85;1" values="0;1;1;0" />
        </circle>
      </svg>
      <figcaption>
        <p class="fm__k">仕組みは壊れる</p>
        <p><strong>hook が落ちたりタイムアウトしたりすると、既定では操作を通す。</strong></p>
        <p class="fm__fix">止めたいときは <code>"onFailure": "block"</code></p>
      </figcaption>
    </figure>

    <figure class="fm__panel" :class="{ on: step >= 2 }">
      <svg viewBox="0 0 460 236" aria-hidden="true">
        <rect
          v-for="f in fences"
          :key="f.w"
          :x="230 - f.w / 2"
          :y="124 - f.h / 2"
          :width="f.w"
          :height="f.h"
          rx="8"
          class="fence"
          :class="{ 'fence--outer': f.i === fences.length - 1 }"
          :style="{ '--i': f.i }"
        />
        <circle cx="230" cy="124" r="11" class="agent" />
      </svg>
      <figcaption>
        <p class="fm__k">やりすぎても止まる</p>
        <p><strong>叱ってルールを足し続けたら、エージェントが自分に柵を張って何もしなくなった。</strong></p>
        <p class="fm__fix">Yegge の逸話（overfencing）。一般化はできない</p>
      </figcaption>
    </figure>
  </div>
</template>

<style scoped>
.fm {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.fm__panel {
  margin: 0;
  padding: 18px 24px 22px;
  border-radius: var(--radius);
  background: var(--surface);
  box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule);
  opacity: 0;
  transform: translateY(8px);
  transition:
    opacity 0.5s var(--ease),
    transform 0.6s var(--ease);
}

.fm__panel.on {
  opacity: 1;
  transform: none;
}

.fm__panel svg {
  display: block;
  width: 100%;
  height: auto;
}

figcaption {
  margin-top: 6px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

figcaption p {
  font-size: 17px !important;
  line-height: 1.6 !important;
}

.fm__k {
  font-size: 13px !important;
  color: var(--accent-ink);
}

.fm__fix {
  font-size: 14px !important;
  color: var(--muted);
}

.box {
  fill: var(--paper);
  stroke: var(--rule);
}

.t-mono {
  fill: var(--ink);
  font-family: var(--font-mono);
  font-size: 14px;
}

.crash__body {
  fill: var(--accent);
}

.crash__x {
  stroke: var(--surface);
  stroke-width: 2;
  stroke-linecap: round;
}

.wire {
  fill: none;
  stroke: var(--ink);
  stroke-width: 1.5;
}

.wire--soft {
  stroke: var(--muted);
  stroke-dasharray: 3 5;
}

.ghost {
  fill: none;
  stroke: var(--muted);
  stroke-width: 1.5;
  stroke-dasharray: 5 6;
}

.dot {
  fill: var(--accent);
}

.fence {
  fill: none;
  stroke: var(--muted);
  stroke-width: 1.5;
  stroke-dasharray: 2 5;
  stroke-linecap: round;
}

.fence--outer {
  stroke: var(--accent);
}

.agent {
  fill: var(--ink);
}

@media (prefers-reduced-motion: no-preference) {
  .on .crash {
    animation: flicker 3.2s steps(1) infinite;
  }

  .on .fence {
    animation: fence-in 6s var(--ease) infinite;
    animation-delay: calc(var(--i) * 0.35s);
  }

  .on .agent {
    animation: wander 6s ease-in-out infinite;
  }
}

@media (prefers-reduced-motion: reduce) {
  .dot {
    display: none;
  }
}

@keyframes flicker {
  0%,
  30% {
    opacity: 1;
  }
  32% {
    opacity: 0.2;
  }
  34%,
  100% {
    opacity: 1;
  }
}

@keyframes fence-in {
  0% {
    opacity: 0;
  }
  8%,
  86% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
}

@keyframes wander {
  0% {
    transform: translate(-70px, 10px);
  }
  10% {
    transform: translate(40px, -18px);
  }
  20% {
    transform: translate(-22px, 16px);
  }
  28% {
    transform: translate(12px, -6px);
  }
  34%,
  100% {
    transform: translate(0, 0);
  }
}
</style>
