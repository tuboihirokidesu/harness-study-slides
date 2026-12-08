<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const P1 = 'M228 200 L382 200'
const P2 = 'M486 200 L950 200'
const ARC = 'M962 186 C962 70 930 40 860 40 L250 40 C186 40 150 52 150 70'
const MOVE = 'M222 150 C290 112 400 118 500 124 C570 128 610 140 642 150'
const tape = Array.from({ length: 24 }, (_, i) => 70 + i * 40)
</script>

<template>
  <svg viewBox="0 0 1056 372" class="four" aria-hidden="true">
    <defs>
      <clipPath id="hf-tape-clip"><rect x="70" y="304" width="892" height="20" /></clipPath>
    </defs>

    <g class="grp" :class="{ on: step >= 4 }">
      <path class="arc" :d="ARC" pathLength="1" />
      <path class="arc__head" d="M143 62 L150 74 L157 62" />
      <path class="arc__head" d="M653 62 L660 74 L667 62" />
      <path class="arc__drop" d="M660 40 L660 72" />
      <text x="556" y="28" text-anchor="middle" class="t-label">点検と改善<tspan dx="14" class="t-sub">再発件数 · 違反件数 · revert 率</tspan></text>
    </g>

    <g class="grp" :class="{ on: step >= 1 }">
      <text x="150" y="98" text-anchor="middle" class="t-label">事前の指示</text>
      <text x="150" y="120" text-anchor="middle" class="t-sub">AGENTS.md · rules · skills</text>
      <rect x="111" y="144" width="104" height="80" rx="8" class="doc doc--3" />
      <rect x="103" y="152" width="104" height="80" rx="8" class="doc doc--2" />
      <rect x="95" y="160" width="104" height="80" rx="8" class="doc" />
      <path d="M111 182 H175 M111 196 H183 M111 210 H160" class="doc__lines" />
      <path :d="P1" class="wire wire--soft" />
      <text x="305" y="230" text-anchor="middle" class="t-cap">読まれたときだけ効く</text>
      <circle r="5" class="dot dot--ask" opacity="0">
        <animateMotion :path="P1" dur="6s" repeatCount="indefinite" calcMode="linear" keyTimes="0;0.4;0.5;0.9;1" keyPoints="0;1;0;0.55;0.55" />
        <animate attributeName="opacity" dur="6s" repeatCount="indefinite" keyTimes="0;0.05;0.38;0.4;0.5;0.55;0.75;0.9;1" values="0;1;1;0;0;1;1;0;0" />
      </circle>
    </g>

    <g class="grp" :class="{ on: step >= 2 }">
      <text x="660" y="98" text-anchor="middle" class="t-label">強制</text>
      <text x="660" y="120" text-anchor="middle" class="t-sub">hooks · lint · 型 · CI</text>
      <path :d="P2" class="wire" />
      <rect x="653" y="140" width="14" height="120" rx="7" class="gate" />
      <rect x="653" y="140" width="14" height="120" rx="7" class="gate__flash">
        <animate attributeName="opacity" dur="4s" repeatCount="indefinite" keyTimes="0;0.38;0.42;0.62;1" values="0;0;1;0;0" />
      </rect>
      <text x="780" y="230" text-anchor="middle" class="t-cap">読まなくても止まる</text>
      <circle cx="962" cy="200" r="9" class="result" />
      <text x="962" y="236" text-anchor="middle" class="t-cap">結果</text>
      <circle r="6" class="dot dot--bad" opacity="0">
        <animateMotion :path="P2" dur="4s" repeatCount="indefinite" calcMode="linear" keyTimes="0;0.4;0.5;1" keyPoints="0;0.343;0.3;0.3" />
        <animate attributeName="opacity" dur="4s" repeatCount="indefinite" keyTimes="0;0.05;0.7;0.85;1" values="0;1;1;0;0" />
      </circle>
      <circle r="5" class="dot dot--ok" opacity="0">
        <animateMotion :path="P2" dur="4s" begin="2s" repeatCount="indefinite" />
        <animate attributeName="opacity" dur="4s" begin="2s" repeatCount="indefinite" keyTimes="0;0.06;0.9;1" values="0;1;1;0" />
      </circle>
    </g>

    <g class="grp" :class="{ on: step >= 3 }">
      <path d="M434 248 L434 304" class="wire wire--soft" />
      <line x1="70" y1="314" x2="962" y2="314" class="track" />
      <g clip-path="url(#hf-tape-clip)">
        <g class="tape">
          <rect v-for="x in tape" :key="x" :x="x" y="310" width="22" height="8" rx="2" class="tape__cell" />
        </g>
      </g>
      <text x="70" y="356" class="t-label">記録</text>
      <text x="116" y="356" class="t-sub">進捗ファイル · ログ · git。次のセッションが状況を取り戻す</text>
    </g>

    <g class="grp" :class="{ on: step >= 5 }">
      <path class="move__line" :d="MOVE" pathLength="1" />
      <path class="move__head" d="M633 140 L643 150 L630 154" />
      <text x="400" y="104" text-anchor="middle" class="t-move">文章で頼んでいたことを、チェックに移す</text>
      <g class="chip" opacity="0">
        <rect x="-14" y="-10" width="28" height="20" rx="4" class="chip__body" />
        <path d="M-8 -3 H8 M-8 3 H4" class="chip__lines" />
        <animateMotion :path="MOVE" dur="3.2s" begin="0.9s" repeatCount="indefinite" calcMode="spline" keyTimes="0;1" keySplines="0.4 0 0.2 1" />
        <animate attributeName="opacity" dur="3.2s" begin="0.9s" repeatCount="indefinite" keyTimes="0;0.1;0.8;1" values="0;1;1;0" />
      </g>
    </g>

    <g class="agent">
      <circle cx="434" cy="200" r="58" class="agent__halo" />
      <circle cx="434" cy="200" r="46" class="agent__body" />
      <text x="434" y="206" text-anchor="middle" class="agent__t">Agent</text>
    </g>
  </svg>
</template>

<style scoped>
.four {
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

.t-label {
  fill: var(--ink);
  font-family: var(--font-sans);
  font-size: 18px;
  letter-spacing: -0.01em;
}

.t-sub {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 12px;
  letter-spacing: 0.02em;
}

.t-cap {
  fill: var(--muted);
  font-family: var(--font-sans);
  font-size: 13px;
}

.doc {
  fill: var(--surface);
  stroke: var(--rule);
}

.doc--2 {
  fill: var(--paper);
}

.doc--3 {
  fill: var(--wash);
}

.doc__lines {
  stroke: var(--faint);
  stroke-width: 3;
  stroke-linecap: round;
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

.gate {
  fill: var(--ink);
}

.gate__flash {
  fill: var(--accent);
  opacity: 0;
}

.result {
  fill: var(--paper);
  stroke: var(--ink);
  stroke-width: 1.5;
}

.dot--ask {
  fill: var(--muted);
}

.dot--bad {
  fill: var(--accent);
}

.dot--ok {
  fill: var(--ok);
}

.track {
  stroke: var(--rule);
}

.tape__cell {
  fill: var(--faint);
}

.arc {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-dasharray: 1 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 1.4s var(--ease);
}

.on .arc {
  stroke-dashoffset: 0;
}

.arc__head,
.arc__drop {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: 0;
  transition: opacity 0.4s var(--ease) 1.1s;
}

.on .arc__head,
.on .arc__drop {
  opacity: 1;
}

.t-move {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 15px;
}

.move__line {
  fill: none;
  stroke: var(--accent);
  stroke-width: 2;
  stroke-linecap: round;
  stroke-dasharray: 1 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 0.9s var(--ease) 0.1s;
}

.on .move__line {
  stroke-dashoffset: 0;
}

.move__head {
  fill: none;
  stroke: var(--accent);
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: 0;
  transition: opacity 0.3s var(--ease) 0.8s;
}

.on .move__head {
  opacity: 1;
}

.chip__body {
  fill: var(--surface);
  stroke: var(--accent);
  stroke-width: 1.5;
}

.chip__lines {
  stroke: var(--accent);
  stroke-width: 2;
  stroke-linecap: round;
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
  font-size: 15px;
  letter-spacing: 0.04em;
}

@media (prefers-reduced-motion: no-preference) {
  .tape {
    animation: tape 2.4s linear infinite;
  }
}

@media (prefers-reduced-motion: reduce) {
  .dot,
  .gate__flash,
  .chip {
    display: none;
  }

  .arc,
  .move__line {
    transition: none;
  }
}

@keyframes tape {
  to {
    transform: translateX(-40px);
  }
}
</style>
