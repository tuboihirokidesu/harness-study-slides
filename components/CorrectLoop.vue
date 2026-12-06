<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const stages = [
  {
    verb: '見つける',
    body: 'コミットや revert、レビュー指摘を読み、ミスを種類に分ける。2回起きたら1つの種類。',
    next: '候補はもう溜まっている',
  },
  {
    verb: '上の段で直す',
    body: '設計 → 型 → lint → テスト → 文書。上で直せないときだけ下へ。文書は判断が要るものだけ。',
    next: '上の段から試す',
  },
  {
    verb: '落ちると確かめる',
    body: '新しいチェックが、過去に実際に起きたミスで落ちるか。ローカルと CI で同じコマンドを使う。',
    extra: '例外はその行に、理由・期限・人の承認を付ける。',
    next: '別のプロジェクトでは',
    hot: true,
  },
  {
    verb: '対応表を持つ',
    body: '規約ごとに、何が強制しているかを書く。強制が無いまま再発したら、その場で上の段で直す。',
    extra: '起きなくなった規約は消す。',
    extraHot: true,
    next: '何から始めるか',
  },
]
</script>

<template>
  <div class="cl">
    <ol class="cl__row">
      <li
        v-for="(s, i) in stages"
        :key="s.verb"
        class="cl__card"
        :class="{ on: step >= i + 1, 'cl__card--hot': s.hot }"
      >
        <span class="cl__no">{{ String(i + 1).padStart(2, '0') }}</span>
        <p class="cl__verb">{{ s.verb }}</p>
        <p class="cl__body">{{ s.body }}</p>
        <p v-if="s.extra" class="cl__extra" :class="{ 'cl__extra--hot': s.extraHot }">{{ s.extra }}</p>
        <p class="cl__next">このあと「{{ s.next }}」</p>
        <svg v-if="i < stages.length - 1" viewBox="0 0 24 24" class="cl__chev" :class="{ on: step >= i + 2 }" aria-hidden="true">
          <path d="M9 5 L16 12 L9 19" />
        </svg>
      </li>
    </ol>

    <svg viewBox="0 0 1056 58" class="cl__loop" :class="{ on: step >= 5 }" aria-hidden="true">
      <path class="cl__arc" pathLength="1" d="M924 2 L924 22 C924 40 912 46 894 46 L162 46 C144 46 132 40 132 22 L132 8" />
      <path class="cl__head" d="M125 15 L132 4 L139 15" />
      <text x="528" y="38" text-anchor="middle" class="cl__label">また注意されたら、01 からもう一周</text>
    </svg>
  </div>
</template>

<style scoped>
.cl__row {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 32px;
}

.cl__card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 20px 20px 18px;
  min-height: 300px;
  border-radius: var(--radius);
  background: var(--surface);
  box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule);
  opacity: 0;
  transform: translateY(10px);
  transition:
    opacity 0.45s var(--ease),
    transform 0.55s var(--ease);
}

.cl__card.on {
  opacity: 1;
  transform: none;
}

.cl__card--hot {
  box-shadow: var(--shadow-surface), 0 0 0 1px color-mix(in srgb, var(--accent) 55%, transparent);
  background: linear-gradient(var(--accent-wash), var(--accent-wash)), var(--surface);
}

.cl__no {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--muted);
}

.cl__verb {
  font-size: 24px !important;
  line-height: 1.3 !important;
  letter-spacing: -0.02em;
  color: var(--ink);
}

.cl__card--hot .cl__verb {
  color: var(--accent-ink);
}

.cl__body,
.cl__extra {
  font-size: 15px !important;
  line-height: 1.65 !important;
}

.cl__extra {
  color: var(--ink);
}

.cl__extra--hot {
  color: var(--accent-ink);
}

.cl__next {
  margin-top: auto !important;
  padding-top: 10px;
  border-top: 1px solid var(--rule);
  font-size: 12px !important;
  line-height: 1.5 !important;
  color: var(--muted);
}

.cl__chev {
  position: absolute;
  top: 50%;
  right: -28px;
  width: 24px;
  height: 24px;
  margin-top: -12px;
  fill: none;
  stroke: var(--muted);
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: 0;
  transition: opacity 0.4s var(--ease) 0.15s;
}

.cl__chev.on {
  opacity: 1;
}

.cl__loop {
  display: block;
  width: 100%;
  height: auto;
  margin-top: 4px;
  overflow: visible;
}

.cl__arc {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 0.9s var(--ease);
}

.cl__head {
  fill: none;
  stroke: var(--accent);
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: 0;
  transition: opacity 0.2s linear 0.75s;
}

.cl__label {
  fill: var(--accent-ink);
  font-family: var(--font-sans);
  font-size: 14px;
  paint-order: stroke;
  stroke: var(--paper);
  stroke-width: 8px;
  opacity: 0;
  transition: opacity 0.4s var(--ease) 0.4s;
}

.cl__loop.on .cl__arc {
  stroke-dashoffset: 0;
}

.cl__loop.on .cl__head,
.cl__loop.on .cl__label {
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .cl__card {
    transform: none;
    transition: opacity 0.2s linear;
  }

  .cl__arc {
    transition: none;
  }
}
</style>
