<script setup lang="ts">
import { onMounted, ref } from 'vue'

const props = withDefaults(defineProps<{ id: string; timeoutMs?: number }>(), { timeoutMs: 8000 })

type Twttr = { widgets: { createTweet: (id: string, el: HTMLElement, opts: Record<string, unknown>) => Promise<HTMLElement | undefined> } }

const host = ref<HTMLElement>()
const state = ref<'loading' | 'ready' | 'failed'>('loading')

const SCRIPT_SRC = 'https://platform.twitter.com/widgets.js'

const loadWidgets = (): Promise<Twttr> => {
  const w = window as unknown as { twttr?: Twttr; __xWidgets?: Promise<Twttr> }
  if (w.twttr?.widgets) return Promise.resolve(w.twttr)
  if (w.__xWidgets) return w.__xWidgets
  w.__xWidgets = new Promise<Twttr>((resolve, reject) => {
    const s = document.createElement('script')
    s.src = SCRIPT_SRC
    s.async = true
    s.charset = 'utf-8'
    s.onload = () => (w.twttr?.widgets ? resolve(w.twttr) : reject(new Error('twttr not found')))
    s.onerror = () => reject(new Error('widgets.js failed'))
    document.head.appendChild(s)
  })
  return w.__xWidgets
}

const withTimeout = <T,>(p: Promise<T>) =>
  Promise.race([p, new Promise<never>((_, reject) => setTimeout(() => reject(new Error('timeout')), props.timeoutMs))])

onMounted(() => {
  withTimeout(
    loadWidgets().then((twttr) =>
      twttr.widgets.createTweet(props.id, host.value!, { lang: 'ja', dnt: true, conversation: 'none', theme: 'light', width: 520 }),
    ),
  )
    .then((el) => {
      state.value = el ? 'ready' : 'failed'
    })
    .catch(() => {
      state.value = 'failed'
    })
})
</script>

<template>
  <div class="xpost" :class="`is-${state}`">
    <div ref="host" class="xpost__embed" />
    <div v-if="state !== 'ready'" class="xpost__fallback">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.xpost {
  position: relative;
  min-width: 0;
}

.xpost__embed :deep(.twitter-tweet) {
  margin: 0 !important;
}

.is-loading .xpost__embed,
.is-failed .xpost__embed {
  position: absolute;
  inset: 0;
  visibility: hidden;
  pointer-events: none;
}

.is-loading .xpost__fallback {
  opacity: 0.55;
}
</style>
