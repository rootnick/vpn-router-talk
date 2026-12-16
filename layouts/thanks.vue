<template>
  <div class="slidev-layout thanks">
    <h1>
      <span>Спасибо</span>
      <span>за внимание</span>
    </h1>
    <slot />
  </div>
</template>

<style scoped>
.thanks {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: var(--bg);
}
h1 {
  margin: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  font-family: 'Unbounded', 'Onest', sans-serif;
  font-weight: 800;
  font-size: 56px;
  line-height: 1.12;
  text-transform: uppercase;
  text-align: center;
  color: var(--accent);
  -webkit-text-stroke: 2px #7d7d7d;
  paint-order: stroke fill;
}
</style>
