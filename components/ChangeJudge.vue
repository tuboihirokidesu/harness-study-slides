<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const RUNS = [836, 906, 976]
const COMP = ['ng', 'ng', 'ng'] as const
const INF = ['ok', 'ng', 'ok'] as const
const BACK = 'M645 56 L645 34 C645 26 639 22 631 22 L84 22 C76 22 70 28 70 36 L70 120'
</script>

<template>
  <svg viewBox="0 0 1056 330" class="cj" aria-hidden="true">
    <g class="agent">
      <circle cx="70" cy="170" r="48" class="agent__halo" />
      <circle cx="70" cy="170" r="38" class="agent__body" />
      <text x="70" y="175" text-anchor="middle" class="agent__t">Agent</text>
    </g>

    <path d="M118 170 L158 170" class="wire" />
    <path d="M151 164 L159 170 L151 176" class="head" />

    <g class="diff">
      <rect x="166" y="102" width="270" height="136" rx="10" class="diff__card" />
      <path d="M166 112 a10 10 0 0 1 10 -10 h250 a10 10 0 0 1 10 10 v20 h-270 z" class="diff__bar" />
      <text x="182" y="122" class="t-file">queries.ts</text>
      <text x="420" y="122" text-anchor="end" class="t-tag">変更</text>
      <g class="diff__line" style="--d: 0.1s">
        <rect x="167" y="142" width="268" height="24" class="diff__del" />
        <text x="180" y="159" class="t-code t-code--del">- queryKey: courseQueries.all()</text>
      </g>
      <g class="diff__line" style="--d: 0.35s">
        <rect x="167" y="168" width="268" height="24" class="diff__add" />
        <text x="180" y="185" class="t-code t-code--add">+ queryKey: ["courses"]</text>
      </g>
      <g class="diff__line" style="--d: 0.6s">
        <text x="180" y="211" class="t-code">  staleTime: 60_000</text>
      </g>
      <text x="301" y="266" text-anchor="middle" class="t-cap">エージェントが書いた変更（規約違反）</text>
    </g>

    <g class="grp" :class="{ on: step >= 1 }">
      <path d="M436 170 L470 170" class="wire" />
      <circle cx="478" cy="170" r="7" class="node" />
      <path d="M485 170 C505 170 500 96 520 96" class="wire" />
      <rect x="520" y="56" width="250" height="80" rx="12" class="card card--hard" />
      <text x="540" y="80" class="t-eyebrow">COMPUTATIONAL</text>
      <text x="540" y="106" class="t-title">lint · 型 · テスト</text>
      <text x="540" y="126" class="t-good">速い · 安い</text>
      <path d="M770 96 L1036 96" class="lane" />
      <g v-for="(r, i) in COMP" :key="`c${i}`" class="run" :style="{ '--d': `${0.35 + i * 0.22}s` }">
        <circle :cx="RUNS[i]" cy="96" r="17" class="run__body run__body--ng" />
        <path :d="`M${RUNS[i] - 6} 90 L${RUNS[i] + 6} 102 M${RUNS[i] + 6} 90 L${RUNS[i] - 6} 102`" class="run__mark run__mark--ng" />
      </g>
      <text x="906" y="138" text-anchor="middle" class="t-good">3回とも同じ答え</text>
      <path class="back" :d="BACK" pathLength="1" />
      <path class="back__head" d="M63 112 L70 124 L77 112" />
      <text x="350" y="14" text-anchor="middle" class="t-back">直し方を書いたエラーを返す → その場で直す</text>
    </g>

    <g class="grp" :class="{ on: step >= 2 }">
      <path d="M485 170 C505 170 500 250 520 250" class="wire wire--soft" />
      <rect x="520" y="210" width="250" height="80" rx="12" class="card card--soft" />
      <text x="540" y="234" class="t-eyebrow">INFERENTIAL</text>
      <text x="540" y="260" class="t-title">AI レビュー · LLM ジャッジ</text>
      <text x="540" y="280" class="t-warn">遅い · 高い</text>
      <path d="M770 250 L1036 250" class="lane lane--soft" />
      <g v-for="(r, i) in INF" :key="`i${i}`" class="run" :style="{ '--d': `${0.35 + i * 0.22}s` }">
        <circle :cx="RUNS[i]" cy="250" r="17" :class="['run__body', r === 'ok' ? 'run__body--miss' : 'run__body--ng']" />
        <path v-if="r === 'ok'" :d="`M${RUNS[i] - 7} 250 L${RUNS[i] - 2} 256 L${RUNS[i] + 8} 243`" class="run__mark run__mark--miss" />
        <path v-else :d="`M${RUNS[i] - 6} 244 L${RUNS[i] + 6} 256 M${RUNS[i] + 6} 244 L${RUNS[i] - 6} 256`" class="run__mark run__mark--ng" />
      </g>
      <text x="906" y="292" text-anchor="middle" class="t-warn">同じ変更でも、答えが変わる</text>
    </g>

    <g class="grp" :class="{ on: step >= 1 }">
      <text x="906" y="56" text-anchor="middle" class="t-runs">同じ変更を3回判定　✗ 見つけた · ✓ 見逃した</text>
    </g>
  </svg>
</template>

<style scoped>
.cj {
  width: 100%;
  height: auto;
  overflow: visible;
}

.grp {
  opacity: 0;
  transition: opacity 0.6s var(--ease);
}

.grp.on {
  opacity: 1;
}

.t-file,
.t-code {
  font-family: var(--font-mono);
  font-size: 12.5px;
  fill: var(--ink);
}

.t-file {
  fill: var(--muted);
  font-size: 12px;
}

.t-code--del {
  fill: color-mix(in srgb, var(--ink) 55%, transparent);
}

.t-code--add {
  fill: var(--ink);
}

.t-tag {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 12px;
}

.t-cap {
  fill: var(--muted);
  font-family: var(--font-sans);
  font-size: 13px;
}

.t-eyebrow {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.1em;
}

.t-title {
  fill: var(--ink);
  font-family: var(--font-sans);
  font-size: 18px;
  letter-spacing: -0.01em;
}

.t-good {
  fill: var(--ok);
  font-family: var(--font-sans);
  font-size: 13px;
}

.t-warn {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 13px;
}

.t-back {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 14px;
}

.t-runs {
  fill: var(--muted);
  font-family: var(--font-sans);
  font-size: 13px;
}

.diff__card {
  fill: var(--surface);
  stroke: var(--rule);
}

.diff__bar {
  fill: var(--wash);
}

.diff__del {
  fill: color-mix(in srgb, var(--accent) 8%, transparent);
}

.diff__add {
  fill: color-mix(in srgb, var(--accent) 18%, transparent);
}

.wire {
  fill: none;
  stroke: var(--ink);
  stroke-width: 1.5;
}

.wire--soft {
  stroke: var(--muted);
  stroke-dasharray: 4 6;
}

.head {
  fill: none;
  stroke: var(--ink);
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.node {
  fill: var(--paper);
  stroke: var(--ink);
  stroke-width: 1.5;
}

.card {
  fill: var(--surface);
  stroke: var(--rule);
}

.card--hard {
  stroke: color-mix(in srgb, var(--ok) 40%, transparent);
}

.card--soft {
  fill: var(--paper);
  stroke: var(--faint);
  stroke-dasharray: 5 5;
}

.lane {
  stroke: var(--rule);
  stroke-width: 1.5;
}

.lane--soft {
  stroke-dasharray: 4 6;
}

.run__body {
  stroke-width: 1.5;
}

.run__body--ng {
  fill: color-mix(in srgb, var(--ok) 12%, var(--surface));
  stroke: color-mix(in srgb, var(--ok) 55%, transparent);
}

.run__body--miss {
  fill: color-mix(in srgb, var(--accent) 14%, var(--surface));
  stroke: var(--accent);
}

.run__mark {
  fill: none;
  stroke-width: 2.2;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.run__mark--ng {
  stroke: var(--ok);
}

.run__mark--miss {
  stroke: var(--accent-ink);
}

.run {
  opacity: 0;
  transform: scale(0.6);
  transform-box: fill-box;
  transform-origin: center;
  transition: opacity 0.35s var(--ease), transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.on .run {
  opacity: 1;
  transform: scale(1);
  transition-delay: var(--d);
}

.back {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-dasharray: 1 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 1.1s var(--ease) 1.1s;
}

.on .back {
  stroke-dashoffset: 0;
}

.back__head {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: 0;
  transition: opacity 0.3s var(--ease) 2s;
}

.on .back__head {
  opacity: 1;
}

.agent__halo {
  fill: var(--wash);
}

.agent__body {
  fill: var(--ink);
}

.agent__t {
  fill: var(--paper);
  font-family: var(--font-mono);
  font-size: 14px;
  letter-spacing: 0.04em;
}

@media (prefers-reduced-motion: no-preference) {
  .diff__line {
    animation: write 0.5s var(--ease) both;
    animation-delay: var(--d);
  }
}

@media (prefers-reduced-motion: reduce) {
  .run,
  .back,
  .back__head {
    transition: none;
  }
}

@keyframes write {
  from {
    opacity: 0;
    transform: translateX(-6px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}
</style>
