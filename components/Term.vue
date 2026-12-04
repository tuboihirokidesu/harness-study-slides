<script setup lang="ts">
withDefaults(defineProps<{ title?: string }>(), { title: 'zsh' })
</script>

<template>
  <figure class="term">
    <figcaption class="term__bar">
      <span class="term__dots"><i /><i /><i /></span>
      <span class="term__title">{{ title }}</span>
    </figcaption>
    <div class="term__body">
      <slot />
    </div>
  </figure>
</template>

<style scoped>
.term {
  margin: 0;
  border-radius: 12px;
  background: #10120f;
  color: #ececea;
  box-shadow: 0 0 0 1px #181d1629, 0 2px 2px -1px #0000001f, 0 8px 8px -4px #00000024, 0 24px 32px -16px #0000003d;
  overflow: hidden;
  font-family: var(--font-mono);
}

.term__bar {
  display: flex;
  align-items: center;
  height: 34px;
  padding: 0 14px;
  border-bottom: 1px solid #ececea14;
  background: #191c17;
}

.term__dots {
  display: flex;
  gap: 6px;
}

.term__dots i {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #ececea24;
}

.term__title {
  flex: 1;
  text-align: center;
  margin-right: 42px;
  font-size: 11px;
  color: #9a9f96;
  letter-spacing: 0.02em;
}

.term__body {
  padding: 18px 22px 20px;
  font-size: 13.5px;
  line-height: 1.75;
}

.term__body :deep(.ln) {
  white-space: pre-wrap;
}

.term__body :deep(.msg) {
  padding-left: 1.4em;
}

.term__body :deep(.gap) {
  margin-top: 10px;
}

.term__body :deep(.d) {
  color: #61685e;
}

.term__body :deep(.e) {
  color: #ff6e81;
}

.term__body :deep(.a) {
  color: #ff8b5d;
}

.term__body :deep(.p) {
  color: #8f9fff;
}

.term__body :deep(.g) {
  color: #8fc79c;
}

.term__body :deep(.w) {
  color: #ececea;
}

.term__body :deep(.m) {
  color: #9a9f96;
}
</style>
