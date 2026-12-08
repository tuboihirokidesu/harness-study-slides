<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const ASK = 'M184 196 L344 196'
const MOVE = 'M178 150 C236 104 340 96 470 96 C540 96 580 92 614 88'
const ARC = 'M1020 280 C1040 280 1040 262 1040 244 L1040 60 C1040 47 1030 40 1012 40 L150 40 C130 40 120 50 120 74'
const tape = Array.from({ length: 26 }, (_, i) => 60 + i * 40)
</script>

<template>
  <svg viewBox="0 0 1056 392" class="map" aria-hidden="true">
    <defs>
      <clipPath id="hm-tape-clip"><rect x="60" y="346" width="960" height="20" /></clipPath>
    </defs>

    <g class="grp" :class="{ on: step >= 4 }">
      <path class="arc" :d="ARC" pathLength="1" />
      <path class="arc__head" d="M113 66 L120 78 L127 66" />
      <path class="arc__drop" d="M840 40 L840 58" />
      <path class="arc__head" d="M833 52 L840 62 L847 52" />
      <text x="580" y="28" text-anchor="middle" class="t-label">点検と改善<tspan dx="14" class="t-sub">再発件数 · 違反件数 · revert 率</tspan></text>
    </g>

    <g class="grp" :class="{ on: step >= 1 }">
      <text x="120" y="100" text-anchor="middle" class="t-label">事前の指示</text>
      <text x="120" y="122" text-anchor="middle" class="t-sub">AGENTS.md · rules · skills</text>
      <rect x="84" y="142" width="96" height="76" rx="8" class="doc doc--3" />
      <rect x="76" y="150" width="96" height="76" rx="8" class="doc doc--2" />
      <rect x="68" y="158" width="96" height="76" rx="8" class="doc" />
      <path d="M84 180 H144 M84 194 H152 M84 208 H130" class="doc__lines" />
      <path :d="ASK" class="wire wire--soft" />
      <text x="264" y="226" text-anchor="middle" class="t-cap">読まれたときだけ効く</text>
      <circle r="5" class="dot dot--ask" opacity="0">
        <animateMotion :path="ASK" dur="6s" repeatCount="indefinite" calcMode="linear" keyTimes="0;0.4;0.5;0.9;1" keyPoints="0;1;0;0.55;0.55" />
        <animate attributeName="opacity" dur="6s" repeatCount="indefinite" keyTimes="0;0.05;0.38;0.4;0.5;0.55;0.75;0.9;1" values="0;1;1;0;0;1;1;0;0" />
      </circle>
    </g>

    <g class="grp" :class="{ on: step >= 2 }">
      <path d="M456 196 L540 196" class="wire" />
      <circle cx="548" cy="196" r="7" class="node" />
      <path d="M555 196 C590 196 584 112 620 112" class="wire" />
      <rect x="620" y="64" width="400" height="96" rx="12" class="card card--hard" />
      <text x="644" y="90" class="t-eyebrow">COMPUTATIONAL · 強制</text>
      <text x="644" y="120" class="t-title">lint · 型 · テスト · hooks · CI</text>
      <text x="644" y="146" class="t-good">速い · 確実 · 安い · 読まなくても止まる</text>
      <g class="tick">
        <circle cx="982" cy="112" r="22" class="tick__pulse" />
        <circle cx="982" cy="112" r="18" class="tick__body" />
        <path d="M973 112 L980 119 L992 105" class="tick__mark" />
      </g>
    </g>

    <g class="grp" :class="{ on: step >= 3 }">
      <path d="M555 196 C590 196 584 280 620 280" class="wire wire--soft" />
      <rect x="620" y="232" width="400" height="96" rx="12" class="card card--soft" />
      <text x="644" y="258" class="t-eyebrow">INFERENTIAL · 推論で判定</text>
      <text x="644" y="288" class="t-title">AI レビュー · LLM ジャッジ</text>
      <text x="644" y="314" class="t-warn">遅い · 高い · 揺れる</text>
      <g class="gauge">
        <path d="M958 296 A24 24 0 0 1 1006 296" class="gauge__arc" />
        <line x1="982" y1="296" x2="982" y2="274" class="gauge__needle" />
        <circle cx="982" cy="296" r="3.5" class="gauge__pin" />
      </g>
    </g>

    <g class="grp" :class="{ on: step >= 4 }">
      <path d="M400 252 L400 346" class="wire wire--soft" />
      <line x1="60" y1="356" x2="1020" y2="356" class="track" />
      <g clip-path="url(#hm-tape-clip)">
        <g class="tape">
          <rect v-for="x in tape" :key="x" :x="x" y="352" width="22" height="8" rx="2" class="tape__cell" />
        </g>
      </g>
      <text x="60" y="388" class="t-label">記録</text>
      <text x="106" y="388" class="t-sub">進捗ファイル · ログ · git。次のセッションが状況を取り戻す</text>
    </g>

    <g class="grp move" :class="{ on: step >= 5 }">
      <path class="move__line" :d="MOVE" pathLength="1" />
      <path class="move__head" d="M604 80 L616 88 L603 95" />
      <text x="392" y="84" text-anchor="middle" class="t-move">文章で頼んでいたことを、チェックに移す</text>
      <g class="chip" opacity="0">
        <rect x="-14" y="-10" width="28" height="20" rx="4" class="chip__body" />
        <path d="M-8 -3 H8 M-8 3 H4" class="chip__lines" />
        <animateMotion :path="MOVE" dur="3.2s" begin="0.9s" repeatCount="indefinite" calcMode="spline" keyTimes="0;1" keySplines="0.4 0 0.2 1" />
        <animate attributeName="opacity" dur="3.2s" begin="0.9s" repeatCount="indefinite" keyTimes="0;0.1;0.8;1" values="0;1;1;0" />
      </g>
    </g>

    <g class="agent">
      <circle cx="400" cy="196" r="56" class="agent__halo" />
      <circle cx="400" cy="196" r="44" class="agent__body" />
      <text x="400" y="202" text-anchor="middle" class="agent__t">Agent</text>
    </g>
  </svg>
</template>

<style scoped>
.map {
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

.t-eyebrow {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.1em;
}

.t-title {
  fill: var(--ink);
  font-family: var(--font-sans);
  font-size: 19px;
  letter-spacing: -0.01em;
}

.t-good {
  fill: var(--ok);
  font-family: var(--font-sans);
  font-size: 14px;
}

.t-warn {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 14px;
}

.t-move {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 15px;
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

.dot--ask {
  fill: var(--muted);
}

.tick__body {
  fill: color-mix(in srgb, var(--ok) 14%, var(--surface));
}

.tick__pulse {
  fill: none;
  stroke: var(--ok);
  stroke-width: 1;
  opacity: 0;
}

.tick__mark {
  fill: none;
  stroke: var(--ok);
  stroke-width: 2.2;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.gauge__arc {
  fill: none;
  stroke: var(--faint);
  stroke-width: 6;
  stroke-linecap: round;
}

.gauge__needle {
  stroke: var(--accent-ink);
  stroke-width: 2;
  stroke-linecap: round;
  transform-box: view-box;
  transform-origin: 982px 296px;
  transform: rotate(-10deg);
}

.gauge__pin {
  fill: var(--accent-ink);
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

  .on .tick__pulse {
    transform-box: fill-box;
    transform-origin: center;
    animation: pulse 1.6s cubic-bezier(0.2, 0.8, 0.2, 1) infinite;
  }

  .on .gauge__needle {
    animation: wobble 3.4s ease-in-out infinite;
  }
}

@media (prefers-reduced-motion: reduce) {
  .dot,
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

@keyframes pulse {
  0% {
    opacity: 0.7;
    transform: scale(0.9);
  }
  70%,
  100% {
    opacity: 0;
    transform: scale(1.45);
  }
}

@keyframes wobble {
  0%,
  100% {
    transform: rotate(-10deg);
  }
  18% {
    transform: rotate(48deg);
  }
  34% {
    transform: rotate(-52deg);
  }
  52% {
    transform: rotate(22deg);
  }
  70% {
    transform: rotate(-36deg);
  }
  86% {
    transform: rotate(56deg);
  }
}
</style>
