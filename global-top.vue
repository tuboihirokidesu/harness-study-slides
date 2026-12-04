<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'
import Mark from './components/Mark.vue'

const { $nav } = useSlideContext()

type Fm = { section?: string; nav?: string; rail?: boolean; tone?: string; layout?: string }

const routes = computed(() => $nav.value.slides)
const current = computed(() => $nav.value.currentSlideRoute)
const fm = computed<Fm>(() => (current.value?.meta?.slide?.frontmatter ?? {}) as Fm)

const visible = computed(() => fm.value.rail !== false && !['cover', 'stage'].includes(fm.value.layout ?? ''))
const dark = computed(() => fm.value.tone === 'dark')

const sections = computed(() =>
  routes.value.reduce<{ name: string; pages: { no: number; label: string }[] }[]>((acc, route) => {
    const f = (route.meta?.slide?.frontmatter ?? {}) as Fm
    if (!f.section) return acc
    const label = f.nav ?? ''
    const last = acc.at(-1)
    if (last && last.name === f.section)
      return [...acc.slice(0, -1), { ...last, pages: [...last.pages, { no: route.no, label }] }]
    return [...acc, { name: f.section, pages: [{ no: route.no, label }] }]
  }, []),
)

const activeSection = computed(() => fm.value.section)
const page = computed(() => current.value?.no ?? 1)
const total = computed(() => routes.value.length)
const treeHeight = (s: { name: string; pages: { label: string }[] }) => {
  const rows = s.name === activeSection.value ? s.pages.filter(p => p.label).length : 0
  return rows ? `${rows * 22 + 8}px` : '0px'
}
const pad = (n: number) => n.toString().padStart(2, '0')
</script>

<template>
  <aside class="rail" :class="{ 'rail--on': visible, 'tone-dark': dark }" aria-label="目次">
    <div class="rail__mark"><Mark :size="40" /></div>

    <div class="rail__search">
      <svg width="12" height="12" viewBox="0 0 16 16" fill="none" aria-hidden="true">
        <circle cx="7" cy="7" r="5.25" stroke="currentColor" stroke-width="1.5" />
        <path d="M11 11l3.5 3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
      </svg>
      <span>ハーネス</span>
      <kbd>⌘K</kbd>
    </div>

    <nav class="rail__nav">
      <div
        v-for="s in sections"
        :key="s.name"
        class="rail__section"
        :class="{ 'is-active': s.name === activeSection }"
      >
        <a class="rail__item" @click="$nav.go(s.pages[0].no)">{{ s.name }}</a>
        <div class="rail__tree" :style="{ maxHeight: treeHeight(s) }">
          <template v-for="p in s.pages" :key="p.no">
            <a
              v-if="p.label"
              class="rail__leaf"
              :class="{ 'is-current': p.no === page }"
              @click="$nav.go(p.no)"
            >{{ p.label }}</a>
          </template>
        </div>
      </div>
    </nav>

    <div class="rail__foot">
      <span class="rail__count num">{{ pad(page) }}<span class="rail__slash">/</span>{{ pad(total) }}</span>
      <span class="rail__event">勉強会 · 2026.12</span>
    </div>
  </aside>
</template>

<style scoped>
.rail {
  position: absolute;
  inset: 0 auto 0 0;
  width: 236px;
  padding: 44px 0 36px 52px;
  display: flex;
  flex-direction: column;
  font-family: var(--font-sans);
  font-feature-settings: 'palt' 1;
  color: var(--muted);
  opacity: 0;
  transform: translateX(-10px);
  transition:
    opacity 0.5s var(--ease),
    transform 0.6s var(--ease),
    color 0.5s var(--ease);
  pointer-events: none;
  z-index: 20;
  background: transparent;
}

.rail--on {
  opacity: 1;
  transform: none;
  pointer-events: auto;
}

.rail__mark {
  margin-bottom: 22px;
}

.rail__search {
  display: flex;
  align-items: center;
  gap: 7px;
  width: 168px;
  height: 28px;
  margin-left: -10px;
  padding: 0 10px;
  border-radius: 999px;
  font-size: 12px;
  color: var(--muted);
  box-shadow: 0 0 0 1px var(--rule);
  background: color-mix(in srgb, var(--surface) 55%, transparent);
  margin-bottom: 30px;
}

.rail__search kbd {
  margin-left: auto;
  font-family: var(--font-sans);
  font-size: 11px;
  color: var(--faint);
}

.tone-dark .rail__search kbd {
  color: var(--muted);
}

.rail__nav {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.rail__item {
  display: block;
  font-size: 13px;
  line-height: 25px;
  letter-spacing: -0.01em;
  color: var(--muted);
  cursor: pointer;
  transition: color 0.3s var(--ease);
}

.rail__section.is-active > .rail__item {
  color: var(--ink);
}

.rail__tree {
  position: relative;
  margin-left: 6px;
  padding-left: 13px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding-top: 2px;
  transition: max-height 0.55s var(--ease);
}

.rail__tree::before {
  content: '';
  position: absolute;
  left: 0;
  top: 4px;
  bottom: 9px;
  width: 1px;
  background: var(--rule);
}

.rail__leaf {
  position: relative;
  font-size: 12px;
  line-height: 22px;
  color: var(--muted);
  white-space: nowrap;
  cursor: pointer;
  transition: color 0.3s var(--ease);
}

.rail__leaf.is-current {
  color: var(--ink);
}

.rail__leaf.is-current::before {
  content: '';
  position: absolute;
  left: -13px;
  top: 5px;
  bottom: 5px;
  width: 1px;
  background: var(--accent);
}

.rail__foot {
  margin-top: auto;
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 12px;
}

.rail__count {
  color: var(--ink);
  font-size: 13px;
}

.rail__slash {
  margin: 0 3px;
  color: var(--faint);
}

.tone-dark .rail__slash {
  color: var(--muted);
}
</style>
