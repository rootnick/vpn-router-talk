<template>
  <div class="page-number">{{ $slidev.nav.currentPage }}</div>
</template>

<style scoped>
.page-number {
  position: absolute;
  right: 44px;
  bottom: 24px;
  font-family: 'Onest', sans-serif;
  font-size: 12px;
  color: #fff;
  opacity: 0.85;
  text-shadow: 0 1px 4px rgba(0, 0, 0, 0.9);
  z-index: 50;
}
</style>
