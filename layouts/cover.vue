<script setup lang="ts">
defineProps<{ line1?: string; line2?: string }>()
const base = import.meta.env.BASE_URL
</script>

<template>
  <div class="slidev-layout cover">
    <h1>
      <span>{{ line1 }}</span>
      <span>{{ line2 }}</span>
    </h1>
    <img class="logo" :src="base + 'img/openwrt-logo.png'" alt="OpenWrt" />
  </div>
</template>

<style scoped>
.cover {
  position: relative;
  height: 100%;
  background: var(--bg);
}
h1 {
  position: absolute;
  left: 56px;
  top: 92px;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-family: 'Unbounded', 'Onest', sans-serif;
  font-weight: 800;
  font-size: 46px;
  line-height: 1.12;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  color: #dcdcdc;
  -webkit-text-stroke: 2px #7d7d7d;
  paint-order: stroke fill;
}
.logo {
  position: absolute;
  left: 54px;
  bottom: 40px;
  width: 500px;
}
</style>
