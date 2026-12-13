<template>
  <div class="alias">
    <div class="terminal">
      <span class="prompt">$</span>
      <div v-for="t in tokens" :key="t.code" class="tok" :class="{ hot: t.hot }">
        <code>{{ t.code }}</code>
        <span class="tick" />
        <span class="note">{{ t.note }}</span>
      </div>
    </div>
    <p class="result">
      Теперь у Mac два адреса: обычный и <b>192.168.1.181</b>, который мы отдадим только торрентам
    </p>
  </div>
</template>

<script setup lang="ts">
const tokens = [
  { code: 'sudo', note: 'от имени администратора' },
  { code: 'ifconfig en0', note: 'сетевая карта' },
  { code: 'alias', note: 'добавить ещё один адрес' },
  { code: '192.168.1.181', note: 'новый IP', hot: true },
  { code: '255.255.255.0', note: 'маска сети' },
]
</script>

<style scoped>
.alias {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 34px;
}
.terminal {
  display: flex;
  align-items: flex-start;
  gap: 22px;
  padding: 34px 34px 26px;
  border-radius: 12px;
  background: #111214;
  border: 1px solid #26272b;
}
.prompt {
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 22px;
  line-height: 1.2;
  color: #5b5e66;
}
.tok {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 96px;
}
code {
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 22px;
  line-height: 1.2;
  font-weight: 500;
  color: #f4f1ee;
  white-space: nowrap;
}
.tick {
  width: 2px;
  height: 18px;
  margin: 10px 0 8px;
  background: #3a3d44;
}
.note {
  max-width: 130px;
  text-align: center;
  font-size: 15px;
  line-height: 1.25;
  color: #9a9a9a;
}
.tok.hot code { color: #ff751f; }
.tok.hot .tick { background: #ff751f; }
.tok.hot .note { color: #ff751f; font-weight: 600; }
.result {
  margin: 0;
  font-size: 20px;
  text-align: center;
  color: #f4f1ee;
}
.result b { color: #ff751f; font-weight: 700; }
</style>
