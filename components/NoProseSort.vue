<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

type Kind = 'restate' | 'enforce' | 'judge'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const bins: { kind: Kind; y: number; eyebrow: string; title: string; sub: string }[] = [
  { kind: 'restate', y: 20, eyebrow: 'コードの言い直し', title: '消す', sub: '型・スクリプト・既存の lint がもう言っている' },
  { kind: 'enforce', y: 108, eyebrow: '機械で判定できる', title: 'チェックにして、文を消す', sub: 'lint・型・テスト。実際の違反で落ちることを確かめる' },
  { kind: 'judge', y: 196, eyebrow: '判断が要る', title: '残す。読み込む場所を絞る', sub: '常に読み込む文書から、スキルやパス限定のルールへ' },
]

const kinds: Kind[] = ['restate', 'enforce', 'judge', 'enforce', 'restate', 'enforce', 'judge', 'enforce']
const widths = [212, 168, 196, 140, 184, 204, 152, 176]

const BAR_X = 24
const SLOT_X = 576
const binY = Object.fromEntries(bins.map((b) => [b.kind, b.y])) as Record<Kind, number>

const bars = kinds.map((kind, i) => {
  const y = 96 + i * 20
  const k = kinds.slice(0, i).filter((other) => other === kind).length
  return {
    kind,
    y,
    w: widths[i],
    landed: `translate(${SLOT_X - BAR_X}px, ${binY[kind] + 16 + k * 12 - y}px) scaleX(0.35)`,
    delay: `${i * 0.06}s`,
  }
})
</script>

<template>
  <svg viewBox="0 0 1056 280" class="nps" :class="[`s${Math.min(step, 3)}`]" aria-hidden="true">
    <rect x="0" y="20" width="264" height="248" rx="12" class="card" />
    <text x="24" y="50" class="t-eyebrow">エージェントが読む文</text>
    <text x="24" y="74" class="t-file">AGENTS.md · rules · skills</text>

    <g class="left">
      <text x="24" y="176" class="t-count">{{ kinds.length }} → {{ kinds.filter((k) => k === 'judge').length }}</text>
      <text x="24" y="206" class="t-sub">残るのは、判断が要る文だけ</text>
    </g>

    <g class="wires">
      <path v-for="b in bins" :key="b.kind" :d="`M264 144 C410 144 410 ${b.y + 36} 552 ${b.y + 36}`" pathLength="1" class="wire" />
    </g>

    <g v-for="b in bins" :key="b.kind" class="bin" :class="`bin--${b.kind}`">
      <rect x="556" :y="b.y" width="500" height="72" rx="12" class="bin__box" />
      <rect x="566" :y="b.y + 10" width="94" height="52" rx="6" class="bin__slot" />
      <text x="680" :y="b.y + 22" class="t-eyebrow">{{ b.eyebrow }}</text>
      <text x="680" :y="b.y + 44" class="t-title">{{ b.title }}</text>
      <text x="680" :y="b.y + 62" class="t-sub">{{ b.sub }}</text>
    </g>

    <rect
      v-for="(bar, i) in bars"
      :key="i"
      :x="BAR_X"
      :y="bar.y"
      :width="bar.w"
      height="7"
      rx="3.5"
      class="bar"
      :class="`bar--${bar.kind}`"
      :style="{ '--landed': bar.landed, transitionDelay: bar.delay }"
    />
  </svg>
</template>

<style scoped>
.nps {
  width: 100%;
  height: auto;
  overflow: visible;
}

.card {
  fill: var(--surface);
  stroke: var(--rule);
}

.t-eyebrow {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.08em;
}

.t-file {
  fill: var(--ink);
  font-family: var(--font-mono);
  font-size: 14px;
}

.t-title {
  fill: var(--ink);
  font-family: var(--font-sans);
  font-size: 18px;
  letter-spacing: -0.01em;
}

.t-sub {
  fill: var(--muted);
  font-family: var(--font-sans);
  font-size: 13px;
}

.wire {
  fill: none;
  stroke: var(--faint);
  stroke-width: 1.2;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 0.8s var(--ease);
}

.bin {
  opacity: 0;
  transition: opacity 0.5s var(--ease);
}

.bin__box {
  fill: var(--surface);
  stroke: var(--rule);
}

.bin__slot {
  fill: var(--wash);
}

.bin--enforce .bin__box {
  stroke: color-mix(in srgb, var(--accent) 55%, transparent);
}

.bin--enforce .t-title {
  fill: var(--accent-ink);
}

.bar {
  fill: var(--ink);
  opacity: 0.2;
  transform-box: fill-box;
  transform-origin: left center;
  transition:
    transform 0.7s var(--ease),
    fill 0.4s var(--ease),
    opacity 0.4s var(--ease);
}

.s1 .wire,
.s2 .wire,
.s3 .wire {
  stroke-dashoffset: 0;
}

.s1 .bin,
.s2 .bin,
.s3 .bin {
  opacity: 1;
}

.s1 .bar,
.s2 .bar,
.s3 .bar {
  opacity: 1;
}

.s1 .bar--restate,
.s2 .bar--restate,
.s3 .bar--restate {
  fill: var(--faint);
}

.s1 .bar--enforce,
.s2 .bar--enforce,
.s3 .bar--enforce {
  fill: var(--accent);
}

.s2 .bar,
.s3 .bar {
  transform: var(--landed);
}

.s3 .bar--restate,
.s3 .bar--enforce {
  opacity: 0;
}

.t-count {
  fill: var(--ink);
  font-family: var(--font-sans);
  font-size: 44px;
  letter-spacing: -0.03em;
}

.left {
  opacity: 0;
  transition: opacity 0.5s var(--ease) 0.4s;
}

.s3 .left {
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .bar,
  .wire {
    transition:
      opacity 0.2s linear,
      fill 0.2s linear;
  }
}
</style>
