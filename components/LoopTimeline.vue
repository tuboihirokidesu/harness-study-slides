<script setup lang="ts">
const stops = [
  { at: 6, who: 'PostToolUse hook', when: '編集の直後', t: '数秒', hot: true },
  { at: 38, who: 'lefthook', when: 'コミット・push の時', t: '数分' },
  { at: 62, who: 'CI', when: 'PR を出した後', t: '4〜9分' },
  { at: 88, who: 'レビュー', when: '人が読んだ後', t: '数日' },
]
</script>

<template>
  <div class="tl">
    <div class="tl__band">
      <span>エージェントがまだ同じ作業の文脈にいる</span>
    </div>
    <div class="tl__axis">
      <div class="tl__line" />
      <div
        v-for="(s, i) in stops"
        :key="s.who"
        class="tl__stop"
        :class="{ 'is-hot': s.hot }"
        :style="{ left: `${s.at}%`, '--i': i }"
      >
        <span class="tl__dot" />
        <span class="tl__t num">{{ s.t }}</span>
        <span class="tl__who">{{ s.who }}</span>
        <span class="tl__when">{{ s.when }}</span>
      </div>
    </div>
    <div class="tl__scale">
      <span>秒</span><span>分</span><span>時間</span><span>日</span>
    </div>
  </div>
</template>

<style scoped>
.tl {
  position: relative;
  padding-top: 8px;
}

.tl__band {
  position: relative;
  height: 40px;
  border-radius: 10px;
  background: linear-gradient(90deg, var(--accent-wash) 0%, var(--accent-wash) 22%, transparent 48%);
  display: flex;
  align-items: center;
  padding-left: 16px;
  font-size: 14px;
  color: var(--accent-ink);
  margin-bottom: 34px;
  animation: band-in 1.4s var(--ease) both 0.2s;
  transform-origin: left;
}

.tl__axis {
  position: relative;
  height: 190px;
}

.tl__line {
  position: absolute;
  left: 0;
  right: 0;
  top: 10px;
  height: 1px;
  background: var(--rule);
}

.tl__stop {
  position: absolute;
  top: 0;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  transform: translateX(-10px);
  animation: stop-in 0.8s var(--ease) both;
  animation-delay: calc(0.35s + var(--i) * 0.14s);
}

.tl__dot {
  width: 21px;
  height: 21px;
  border-radius: 50%;
  background: var(--paper);
  box-shadow: inset 0 0 0 1px var(--faint);
  position: relative;
}

.tl__dot::after {
  content: '';
  position: absolute;
  inset: 7px;
  border-radius: 50%;
  background: var(--faint);
}

.is-hot .tl__dot {
  box-shadow: inset 0 0 0 1px var(--accent), 0 0 0 6px var(--accent-wash);
}

.is-hot .tl__dot::after {
  background: var(--accent);
}

.tl__t {
  margin-top: 20px;
  font-size: 44px;
  letter-spacing: -0.03em;
  color: var(--ink);
  line-height: 1;
}

.is-hot .tl__t {
  color: var(--accent-ink);
}

.tl__who {
  margin-top: 14px;
  font-size: 17px;
  color: var(--ink);
  white-space: nowrap;
}

.tl__when {
  margin-top: 2px;
  font-size: 14px;
  color: var(--muted);
  white-space: nowrap;
}

.tl__scale {
  display: flex;
  justify-content: space-between;
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  color: var(--faint);
  border-top: 1px dashed var(--rule);
  padding-top: 8px;
}

@keyframes stop-in {
  from {
    opacity: 0;
    transform: translate(-10px, 8px);
  }
}

@keyframes band-in {
  from {
    opacity: 0;
    transform: scaleX(0.3);
  }
}
</style>
