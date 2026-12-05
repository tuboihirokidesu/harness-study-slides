<script setup lang="ts">
const rungs = [
  { jp: '設計', en: 'architecture', what: '正しいやり方を1つにする', ex: '直叩きエージェントの性質を `packages/direct-agents` の表1か所に持つ' },
  { jp: '型', en: 'types', what: '悪い状態を書けなくする', ex: '添付の読み方を `false | "sandbox" | "model"` の型にし、ほかの値を書けなくする' },
  { jp: 'lint', en: 'lint', what: 'エラーに直し方を書く', ex: '`aiws/no-let` と Effect の禁止（PR5349）', hot: true },
  { jp: 'テスト', en: 'tests', what: '振る舞いを確かめる', ex: '直す前のコードで落ちることを先に確かめる' },
  { jp: '文書', en: 'docs', what: '判断が要るものだけ', ex: '引き返せる変更か、引き返せない変更か' },
]

const md = (s: string) => s.replace(/`([^`]+)`/g, '<code>$1</code>')
</script>

<template>
  <ol class="ladder">
    <li v-for="(r, i) in rungs" :key="r.en" v-click="i + 1" class="rung" :class="{ 'rung--hot': r.hot }">
      <span class="rung__no num">{{ String(i + 1).padStart(2, '0') }}</span>
      <span class="rung__jp">{{ r.jp }}</span>
      <span class="rung__what">{{ r.what }}</span>
      <span class="rung__ex" v-html="md(r.ex)" />
    </li>
  </ol>
</template>

<style scoped>
.ladder {
  list-style: none;
  margin: 0;
  padding: 0;
  position: relative;
}

.ladder::before {
  content: '';
  position: absolute;
  left: 15px;
  top: 30px;
  bottom: 30px;
  width: 1px;
  background: linear-gradient(var(--rule), var(--rule)) no-repeat;
}

.rung {
  position: relative;
  display: grid;
  grid-template-columns: 48px 96px 260px 1fr;
  align-items: baseline;
  padding: 17px 0;
  border-bottom: 1px solid var(--rule);
}

.rung:last-child {
  border-bottom: 0;
}

.rung__no {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--muted);
  position: relative;
}

.rung__jp {
  font-size: 28px;
  letter-spacing: -0.02em;
  color: var(--ink);
}

.rung__what {
  font-size: 19px;
  color: var(--ink);
}

.rung__ex {
  font-size: 15px;
  line-height: 1.6;
  color: var(--muted);
}

.rung--hot .rung__jp {
  color: var(--accent-ink);
}

.rung--hot::after {
  content: '';
  position: absolute;
  inset: 4px -16px;
  border-radius: 10px;
  background: var(--accent-wash);
  z-index: -1;
}
</style>
