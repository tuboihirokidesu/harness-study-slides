<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const tilt = ref({ x: 0, y: 0 })
const target = { x: 0, y: 0 }
const state = { raf: 0 }

const onMove = (e: PointerEvent) => {
  target.x = (e.clientX / window.innerWidth - 0.5) * 2
  target.y = (e.clientY / window.innerHeight - 0.5) * 2
}

const tick = () => {
  tilt.value = {
    x: tilt.value.x + (target.x - tilt.value.x) * 0.06,
    y: tilt.value.y + (target.y - tilt.value.y) * 0.06,
  }
  state.raf = requestAnimationFrame(tick)
}

onMounted(() => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  window.addEventListener('pointermove', onMove, { passive: true })
  state.raf = requestAnimationFrame(tick)
})

onBeforeUnmount(() => {
  window.removeEventListener('pointermove', onMove)
  cancelAnimationFrame(state.raf)
})

const layers = [
  { jp: '設計', en: 'architecture', note: '正しいやり方を1つにする' },
  { jp: '型', en: 'types', note: '悪い状態を書けなくする' },
  { jp: 'lint', en: 'lint', note: 'エラーに直し方を書く', hot: true },
  { jp: 'テスト', en: 'tests', note: '振る舞いを確かめる' },
  { jp: '文書', en: 'docs', note: '判断が要るものだけ' },
]
</script>

<template>
  <div class="stack" aria-hidden="true">
    <div
      class="stack__scene"
      :style="{ transform: `rotateX(${58 - tilt.y * 6}deg) rotateZ(${-38 + tilt.x * 8}deg)` }"
    >
      <div
        v-for="(l, i) in layers"
        :key="l.en"
        class="plate"
        :class="{ 'plate--hot': l.hot }"
        :style="{ '--i': i, '--z': `${(layers.length - 1 - i) * 54}px` }"
      >
        <div class="plate__face">
          <span class="plate__idx num">{{ String(i + 1).padStart(2, '0') }}</span>
          <span class="plate__en">{{ l.en }}</span>
          <span class="plate__jp">{{ l.jp }}</span>
        </div>
        <div class="plate__side" />
      </div>
      <div class="stack__shadow" />
    </div>
  </div>
</template>

<style scoped>
.stack {
  position: relative;
  width: 520px;
  height: 520px;
  perspective: 2400px;
}

.stack__scene {
  position: absolute;
  left: 50%;
  top: 60%;
  width: 300px;
  height: 300px;
  margin: -150px 0 0 -150px;
  transform-style: preserve-3d;
  transform: rotateX(58deg) rotateZ(-38deg);
}

.stack__shadow {
  position: absolute;
  inset: 8%;
  border-radius: 28px;
  background: radial-gradient(closest-side, #181d1622, transparent);
  transform: translateZ(-30px);
  filter: blur(14px);
}

.plate {
  position: absolute;
  inset: 0;
  transform-style: preserve-3d;
  transform: translateZ(var(--z));
  animation:
    plate-in 1.1s var(--ease) both,
    plate-float 6s ease-in-out infinite;
  animation-delay: calc(0.25s + var(--i) * 0.11s), calc(1.4s + var(--i) * 0.35s);
}

.plate__face {
  position: absolute;
  inset: 0;
  border-radius: 22px;
  background: linear-gradient(140deg, #ffffff 0%, #fbfbfa 60%, #f1f1ef 100%);
  box-shadow:
    0 0 0 1px #181d1614,
    inset 0 1px 0 #fff,
    0 18px 30px -18px #181d1630;
  padding: 22px 26px;
  display: grid;
  grid-template-columns: 1fr auto;
  grid-template-rows: auto 1fr auto;
}

.plate__side {
  position: absolute;
  left: 0;
  right: 0;
  bottom: -9px;
  height: 9px;
  border-radius: 0 0 22px 22px;
  background: #e4e4e1;
  transform-origin: top;
  transform: rotateX(-90deg);
}

.plate__idx {
  font-family: var(--font-mono);
  font-size: 13px;
  color: var(--muted);
}

.plate__jp {
  grid-column: 1 / -1;
  grid-row: 3;
  justify-self: end;
  font-size: 30px;
  line-height: 1;
  letter-spacing: -0.02em;
  color: var(--ink);
}

.plate__en {
  justify-self: end;
  font-family: var(--font-mono);
  font-size: 12px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--faint);
}

.plate--hot .plate__face {
  background: linear-gradient(140deg, #fff7f2 0%, #ffe9dd 55%, #ffd9c6 100%);
  box-shadow:
    0 0 0 1px #ff8b5d55,
    inset 0 1px 0 #fff,
    0 24px 40px -18px #ff6f3f66;
}

.plate--hot .plate__side {
  background: #f5b79c;
}

.plate--hot .plate__jp {
  color: #a8380a;
}

.plate--hot .plate__en {
  color: #e48a62;
}

@keyframes plate-in {
  from {
    opacity: 0;
    transform: translateZ(calc(var(--z) + 160px));
  }
  to {
    opacity: 1;
    transform: translateZ(var(--z));
  }
}

@keyframes plate-float {
  0%,
  100% {
    transform: translateZ(var(--z));
  }
  50% {
    transform: translateZ(calc(var(--z) + 6px));
  }
}

@media (prefers-reduced-motion: reduce) {
  .plate {
    animation: none;
  }
}
</style>
