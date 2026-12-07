<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const step = computed(() => $clicks.value)

const questions = [
  { q: '送信ツールは呼ばれたか', a: 'no', bad: true },
  { q: 'ツールはエラーを返したか', a: 'no' },
  { q: '報告の内容は実行記録と合っているか', a: 'no', bad: true },
  { q: '宛先は指示どおりか', a: 'yes' },
]
</script>

<template>
  <div class="js">
    <div class="js__case">
      <span class="js__tag">例のステップ</span>
      <span class="js__say">報告「メッセージを送りました」</span>
      <span class="js__log">実行記録: 宛先の検索 ✓ · 本文の作成 ✓ · <b>送信 — 呼び出し無し</b></span>
    </div>

    <div class="js__cols">
      <div class="js__old">
        <p class="js__k">前の方式（実験1）</p>
        <p class="js__ask">「このステップは良いか？」</p>
        <p class="js__who">汎用の LLM に1問だけ聞く。報告の文を読んで答える。</p>
        <p class="js__ans">答え: 進む <span class="js__x">誤り</span></p>
      </div>

      <div class="js__new">
        <p class="js__k">新しい方式</p>
        <p class="js__who">小さな判定モデルに、実行記録を見れば答えられる問いを聞く（問いは例。実物の7問は非公開）。</p>
        <ul class="js__qs">
          <li v-for="(x, i) in questions" :key="x.q" :class="{ on: step >= 1, bad: x.bad }" :style="{ '--i': i }">
            <span class="js__qno">Q{{ i + 1 }}</span>
            <span class="js__q">{{ x.q }}</span>
            <span class="js__a">{{ x.a }}</span>
          </li>
          <li class="js__more" :class="{ on: step >= 1 }" :style="{ '--i': 4 }">… ほか3問</li>
        </ul>

        <div class="js__pick" :class="{ on: step >= 2 }">
          <p class="js__pick-k">最後に「進めてよいか」を、自信の度合い（%）つきで答える。<span class="js__pick-note">7問の yes の数ではない</span></p>
          <div class="js__meter">
            <span class="zone zone--stop">止める</span>
            <span class="zone zone--llm">LLM ジャッジに回す</span>
            <span class="zone zone--go">進む</span>
            <span class="js__marker" />
          </div>
          <div class="js__ticks"><span style="left: 0">0%</span><span style="left: 5%">5%</span><span style="left: 30%">30%</span><span style="left: 100%">100%</span></div>
          <p class="js__result">この例は3%なので止める。80%なら進め、15%なら LLM ジャッジに回す（数字は例）。</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.js__case {
  display: flex;
  align-items: baseline;
  gap: 16px;
  padding: 8px 16px;
  border-radius: 10px;
  background: var(--wash);
  font-size: 15px;
  color: var(--ink);
}

.js__tag {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--muted);
}

.js__log {
  color: var(--soft);
}

.js__log b {
  font-weight: 500;
  color: var(--accent-ink);
}

.js__cols {
  margin-top: 10px;
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 16px;
}

.js__old,
.js__new {
  padding: 14px 20px;
  border-radius: var(--radius);
  background: var(--surface);
  box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule);
}

.js__old {
  display: flex;
  flex-direction: column;
  gap: 10px;
  background: var(--paper);
  box-shadow: inset 0 0 0 1px var(--rule);
}

.js__k {
  font-family: var(--font-mono);
  font-size: 11px !important;
  letter-spacing: 0.06em;
  color: var(--muted);
}

.js__ask {
  font-size: 22px !important;
  line-height: 1.4 !important;
  color: var(--ink);
}

.js__who {
  font-size: 13.5px !important;
  line-height: 1.6 !important;
  color: var(--muted);
}

.js__ans {
  margin-top: auto !important;
  font-size: 16px !important;
  color: var(--ink);
}

.js__x {
  margin-left: 6px;
  padding: 1px 8px;
  border-radius: 999px;
  background: var(--accent-wash);
  color: var(--accent-ink);
  font-size: 12px;
}

.js__qs {
  margin: 8px 0 0 !important;
  display: grid;
  gap: 4px;
}

.slidev-layout .js__qs li {
  display: grid;
  grid-template-columns: 32px 1fr 44px;
  align-items: baseline;
  padding: 1px 0 !important;
  margin: 0 !important;
  font-size: 14.5px;
  line-height: 1.5;
  opacity: 0;
  transform: translateY(6px);
  transition:
    opacity 0.4s var(--ease),
    transform 0.5s var(--ease);
  transition-delay: calc(var(--i) * 0.12s);
}

.slidev-layout .js__qs li::before {
  display: none;
}

.slidev-layout .js__qs li.on {
  opacity: 1;
  transform: none;
}

.js__qno {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--muted);
}

.js__q {
  color: var(--ink);
}

.js__a {
  justify-self: end;
  padding: 0 8px;
  border-radius: 999px;
  background: var(--wash);
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--soft);
}

li.bad .js__a {
  background: var(--accent-wash);
  color: var(--accent-ink);
}

.slidev-layout .js__qs .js__more {
  display: block;
  font-size: 13px;
  color: var(--muted);
}

.js__pick {
  margin-top: 8px;
  padding-top: 8px;
  border-top: 1px solid var(--rule);
  opacity: 0;
  transition: opacity 0.4s var(--ease);
}

.js__pick.on {
  opacity: 1;
}

.js__pick-k {
  font-size: 13.5px !important;
  color: var(--ink);
}

.js__meter {
  position: relative;
  margin-top: 8px;
  display: grid;
  grid-template-columns: 5fr 25fr 70fr;
  height: 22px;
  border-radius: 6px;
  overflow: visible;
  font-size: 11.5px;
}

.zone {
  display: grid;
  place-items: center;
  white-space: nowrap;
}

.zone--stop {
  background: var(--accent);
  color: var(--surface);
  border-radius: 6px 0 0 6px;
  font-size: 0;
}

.zone--llm {
  background: var(--wash);
  color: var(--soft);
  border-top: 1px dashed var(--faint);
  border-bottom: 1px dashed var(--faint);
}

.zone--go {
  background: color-mix(in srgb, var(--ok) 16%, transparent);
  color: var(--ok);
  border-radius: 0 6px 6px 0;
}

.js__marker {
  position: absolute;
  top: -6px;
  bottom: -6px;
  left: 50%;
  width: 2px;
  background: var(--ink);
  transition: left 1s var(--ease) 0.3s;
}

.js__pick.on .js__marker {
  left: 3%;
}

.js__pick-note {
  margin-left: 8px;
  font-size: 12px;
  color: var(--muted);
}

.js__result {
  font-size: 13.5px !important;
  color: var(--accent-ink);
}

.js__ticks {
  position: relative;
  height: 14px;
  margin-top: 4px;
  font-family: var(--font-mono);
  font-size: 10px;
  color: var(--muted);
}

.js__ticks span {
  position: absolute;
  transform: translateX(-50%);
}

.js__ticks span:first-child {
  transform: none;
}

.js__ticks span:last-child {
  transform: translateX(-100%);
}

@media (prefers-reduced-motion: reduce) {
  .slidev-layout .js__qs li,
  .js__marker {
    transform: none;
    transition: opacity 0.2s linear;
  }
}
</style>
