<script setup lang="ts">
defineProps<{
  heading?: string
  caption?: string
  link?: string
  image?: string
  fit?: 'contain' | 'crop'
  dark?: boolean
  wide?: boolean
  note?: string
}>()
const base = import.meta.env.BASE_URL
const src = (p: string) => base + p.replace(/^\//, '')
const linkLabel = (u?: string) => (u || '').replace(/^https?:\/\//, '').replace(/\/$/, '')
</script>

<template>
  <div class="slidev-layout shot">
    <h1 v-if="heading">{{ heading }}</h1>
    <p v-if="caption" class="subtitle">{{ caption }}</p>
    <p v-if="link" class="subtitle">
      <a :href="link" target="_blank" rel="noopener">{{ linkLabel(link) }}</a>
    </p>
    <div class="stage" :class="{ crop: fit === 'crop', dark, wide }">
      <img v-if="image" :src="src(image)" alt="" />
      <slot v-else />
    </div>
    <p v-if="note" class="note">{{ note }}</p>
  </div>
</template>

<style scoped>
.shot {
  height: 100%;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  padding: 52px var(--pad-x) 30px;
  background: var(--bg);
}
h1 {
  margin: 0 0 22px;
  font-size: 34px;
  line-height: 1.1;
  font-weight: 800;
  letter-spacing: -0.025em;
  color: var(--accent);
}
.subtitle {
  margin: -4px 0 18px;
  text-align: center;
  font-size: 21px;
  font-weight: 500;
  color: var(--text);
}
.subtitle a {
  color: var(--text);
  text-decoration: none;
  border-bottom: 1px solid var(--accent);
}
.stage {
  flex: 1;
  min-height: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.stage img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  border-radius: var(--radius);
}
/* схема на всю ширину слайда, без боковых отступов */
.stage.wide {
  margin: 0 calc(var(--pad-x) * -1);
}
.stage.wide img {
  width: 100%;
  max-width: none;
  border-radius: 0;
}
/* тёмная версия светлого скриншота (инверсия), включается dark: true */
.stage.dark img {
  filter: invert(1) hue-rotate(180deg);
}
/* длинные скриншоты: показываем верх, низ плавно уходит в фон */
.stage.crop {
  position: relative;
  align-items: flex-start;
  overflow: hidden;
  border-radius: var(--radius);
}
.stage.crop::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 22%;
  background: linear-gradient(to bottom, rgba(5, 5, 5, 0), var(--bg));
  pointer-events: none;
}
.stage.crop img {
  width: 100%;
  max-height: none;
  height: auto;
  border-radius: 0;
}

.note {
  margin: 14px 0 0;
  padding: 10px 14px;
  border-left: 3px solid var(--accent);
  background: #111214;
  border-radius: 0 8px 8px 0;
  font-size: 16px;
  line-height: 1.35;
  color: #c9cbd1;
}
</style>
