<script setup lang="ts">
defineProps<{ image: string }>()
const base = import.meta.env.BASE_URL
</script>

<template>
  <div class="slidev-layout picture">
    <img :src="base + image.replace(/^\//, '')" alt="" />
  </div>
</template>

<style scoped>
.picture {
  height: 100%;
  box-sizing: border-box;
  padding: 24px 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg);
}
img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  border-radius: 14px;
}
</style>
