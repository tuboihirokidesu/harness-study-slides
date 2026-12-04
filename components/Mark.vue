<script setup lang="ts">
const props = withDefaults(defineProps<{ size?: number }>(), { size: 40 })
const id = `m${Math.random().toString(36).slice(2, 8)}`
</script>

<template>
  <svg
    class="mark"
    :width="props.size"
    :height="props.size"
    viewBox="0 0 64 64"
    role="img"
    aria-label="ハーネス勉強会のマーク"
  >
    <defs>
      <linearGradient :id="`${id}-bg`" x1="6" y1="4" x2="58" y2="62" gradientUnits="userSpaceOnUse">
        <stop offset="0" stop-color="#ffb36b" />
        <stop offset="0.45" stop-color="#ff6f8f" />
        <stop offset="1" stop-color="#8b5cf6" />
      </linearGradient>
      <radialGradient :id="`${id}-glow`" cx="18" cy="14" r="34" gradientUnits="userSpaceOnUse">
        <stop offset="0" stop-color="#fff" stop-opacity=".55" />
        <stop offset="1" stop-color="#fff" stop-opacity="0" />
      </radialGradient>
      <linearGradient :id="`${id}-edge`" x1="32" y1="0" x2="32" y2="64" gradientUnits="userSpaceOnUse">
        <stop offset="0" stop-color="#fff" stop-opacity=".6" />
        <stop offset="1" stop-color="#fff" stop-opacity="0" />
      </linearGradient>
    </defs>
    <rect x="2" y="2" width="60" height="60" rx="15" :fill="`url(#${id}-bg)`" />
    <rect x="2" y="2" width="60" height="60" rx="15" :fill="`url(#${id}-glow)`" />
    <rect x="2.5" y="2.5" width="59" height="59" rx="14.5" fill="none" :stroke="`url(#${id}-edge)`" />
    <g fill="none" stroke="#fff" stroke-linecap="round" stroke-linejoin="round">
      <path d="M20 17h-3.5a3 3 0 0 0-3 3v24a3 3 0 0 0 3 3H20" stroke-width="3.6" opacity=".95" />
      <path d="M44 17h3.5a3 3 0 0 1 3 3v24a3 3 0 0 1-3 3H44" stroke-width="3.6" opacity=".95" />
      <path class="mark__tick" d="M23.5 32.5l6 6 11-13" stroke-width="4.4" />
    </g>
  </svg>
</template>

<style scoped>
.mark {
  display: block;
  filter: drop-shadow(0 1px 1px #181d1614) drop-shadow(0 6px 10px #ff6f8f2e);
}
</style>
