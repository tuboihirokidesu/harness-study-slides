<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{ id: string; title: string }>()

const playing = ref(false)
const thumbFailed = ref(false)

const thumb = `https://i.ytimg.com/vi/${props.id}/hqdefault.jpg`
const src = `https://www.youtube-nocookie.com/embed/${props.id}?autoplay=1&rel=0&modestbranding=1`
const watchUrl = `https://www.youtube.com/watch?v=${props.id}`
</script>

<template>
  <div class="yt">
    <iframe
      v-if="playing"
      class="yt__frame"
      :src="src"
      :title="title"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      referrerpolicy="strict-origin-when-cross-origin"
    />
    <button v-else type="button" class="yt__poster" :aria-label="`再生: ${title}`" @click="playing = true">
      <img v-if="!thumbFailed" :src="thumb" alt="" class="yt__img" @error="thumbFailed = true" />
      <span v-else class="yt__offline">{{ title }}</span>
      <span class="yt__play" aria-hidden="true">
        <svg viewBox="0 0 68 48"><path class="yt__play-bg" d="M66.5 7.7c-.8-2.9-3-5.2-5.9-6C55.3.3 34 .3 34 .3S12.7.3 7.4 1.7c-2.9.8-5.1 3.1-5.9 6C.1 13 .1 24 .1 24s0 11 1.4 16.3c.8 2.9 3 5.2 5.9 6C12.7 47.7 34 47.7 34 47.7s21.3 0 26.6-1.4c2.9-.8 5.1-3.1 5.9-6 1.4-5.3 1.4-16.3 1.4-16.3s0-11-1.4-16.3z" /><path d="M45 24 27 14v20z" fill="#fff" /></svg>
      </span>
    </button>
    <a class="yt__link" :href="watchUrl" target="_blank" rel="noopener">YouTube で開く</a>
  </div>
</template>

<style scoped>
.yt {
  position: relative;
}

.yt__frame,
.yt__poster {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
  border-radius: 8px;
  overflow: hidden;
}

.yt__poster {
  position: relative;
  padding: 0;
  cursor: pointer;
  background: var(--wash);
  box-shadow: inset 0 0 0 1px var(--rule);
}

.yt__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.yt__offline {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  padding: 16px;
  font-size: 14px;
  color: var(--muted);
}

.yt__play {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 54px;
  transform: translate(-50%, -50%);
  transition: transform 0.2s var(--ease);
}

.yt__play-bg {
  fill: #212121;
  fill-opacity: 0.8;
  transition: fill 0.2s var(--ease), fill-opacity 0.2s var(--ease);
}

.yt__poster:hover .yt__play-bg,
.yt__poster:focus-visible .yt__play-bg {
  fill: #f00;
  fill-opacity: 1;
}

.yt__poster:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

.yt__link {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}
</style>
