<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)
</script>

<template>
  <svg viewBox="0 0 1056 372" class="gs" aria-hidden="true">
    <g class="grp" :class="{ on: step >= 1 }">
      <rect x="30" y="120" width="252" height="120" rx="12" class="card" />
      <text x="54" y="150" class="t-eyebrow">GUIDES</text>
      <text x="54" y="182" class="t-title">事前に導く</text>
      <text x="54" y="214" class="t-sub">AGENTS.md · skills · 型の設計</text>
      <path d="M284 180 L356 180" class="wire" />
      <path d="M348 174 L357 180 L348 186" class="head" />
      <text x="320" y="168" text-anchor="middle" class="t-tiny">feedforward</text>
    </g>

    <g class="grp" :class="{ on: step >= 2 }">
      <text x="640" y="34" class="t-eyebrow">SENSORS · 事後に観察する</text>
      <path d="M456 180 L560 180" class="wire" />
      <circle cx="570" cy="180" r="8" class="node" />
      <text x="570" y="210" text-anchor="middle" class="t-cap">変更</text>
      <path d="M578 180 C612 180 606 100 638 100" class="wire" />
      <rect x="640" y="48" width="376" height="104" rx="12" class="card card--hard" />
      <text x="664" y="76" class="t-eyebrow">COMPUTATIONAL</text>
      <text x="664" y="106" class="t-title">テスト · lint · 型</text>
      <text x="664" y="134" class="t-good">速い · 確実 · 安い</text>
      <g class="tick">
        <circle cx="966" cy="100" r="22" class="tick__pulse" />
        <circle cx="966" cy="100" r="18" class="tick__body" />
        <path d="M957 100 L964 107 L976 93" class="tick__mark" />
      </g>
      <path class="loop" d="M1026 100 C1040 100 1040 120 1040 140 L1040 330 C1040 352 1020 356 990 356 L470 356 C424 356 412 316 412 232" pathLength="1" />
      <path d="M405 242 L412 230 L419 242" class="head head--loop" />
      <text x="700" y="346" text-anchor="middle" class="t-tiny t-tiny--accent">feedback · エージェントが読める形で返す（直し方を書いたエラー）</text>
    </g>

    <g class="grp" :class="{ on: step >= 3 }">
      <path d="M578 180 C612 180 606 262 638 262" class="wire wire--soft" />
      <rect x="640" y="210" width="376" height="104" rx="12" class="card card--soft" />
      <text x="664" y="238" class="t-eyebrow">INFERENTIAL</text>
      <text x="664" y="268" class="t-title">AI レビュー · LLM ジャッジ</text>
      <text x="664" y="296" class="t-warn">遅い · 高い · 揺れる</text>
      <g class="gauge">
        <path d="M942 280 A24 24 0 0 1 990 280" class="gauge__arc" />
        <text x="934" y="296" class="t-tiny">×</text>
        <text x="992" y="296" class="t-tiny">✓</text>
        <line x1="966" y1="280" x2="966" y2="258" class="gauge__needle" />
        <circle cx="966" cy="280" r="3.5" class="gauge__pin" />
      </g>
    </g>

    <g class="agent">
      <circle cx="410" cy="180" r="56" class="agent__halo" />
      <circle cx="410" cy="180" r="44" class="agent__body" />
      <text x="410" y="186" text-anchor="middle" class="agent__t">Agent</text>
    </g>
  </svg>
</template>

<style scoped>
.gs {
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

.card {
  fill: var(--surface);
  stroke: var(--rule);
}

.card--hard {
  stroke: color-mix(in srgb, var(--ok) 40%, transparent);
}

.card--soft {
  fill: var(--paper);
  stroke-dasharray: 5 5;
  stroke: var(--faint);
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

.t-sub {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 12px;
}

.t-good {
  fill: var(--ok);
  font-size: 14px;
}

.t-warn {
  fill: var(--accent-ink);
  font-size: 14px;
}

.t-cap {
  fill: var(--muted);
  font-size: 13px;
}

.t-tiny {
  fill: var(--muted);
  font-family: var(--font-mono);
  font-size: 11px;
}

.t-tiny--accent {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 13px;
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

.head--loop {
  stroke: var(--accent);
  opacity: 0;
  transition: opacity 0.4s var(--ease) 1.3s;
}

.on .head--loop {
  opacity: 1;
}

.node {
  fill: var(--paper);
  stroke: var(--ink);
  stroke-width: 1.5;
}

.loop {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-dasharray: 1 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 1.5s var(--ease) 0.2s;
}

.on .loop {
  stroke-dashoffset: 0;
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
  transform-origin: 966px 280px;
  transform: rotate(-10deg);
}

.gauge__pin {
  fill: var(--accent-ink);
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
  .loop {
    transition: none;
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
