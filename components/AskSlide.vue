<script setup lang="ts">
const qrPath = 'M0 0h7v1h-7zM12 0h1v1h-1zM16 0h2v1h-2zM19 0h3v1h-3zM23 0h1v1h-1zM26 0h7v1h-7zM0 1h1v1h-1zM6 1h1v1h-1zM9 1h2v1h-2zM12 1h1v1h-1zM15 1h1v1h-1zM24 1h1v1h-1zM26 1h1v1h-1zM32 1h1v1h-1zM0 2h1v1h-1zM2 2h3v1h-3zM6 2h1v1h-1zM8 2h2v1h-2zM14 2h2v1h-2zM21 2h1v1h-1zM23 2h1v1h-1zM26 2h1v1h-1zM28 2h3v1h-3zM32 2h1v1h-1zM0 3h1v1h-1zM2 3h3v1h-3zM6 3h1v1h-1zM8 3h3v1h-3zM12 3h1v1h-1zM15 3h1v1h-1zM17 3h1v1h-1zM19 3h1v1h-1zM22 3h2v1h-2zM26 3h1v1h-1zM28 3h3v1h-3zM32 3h1v1h-1zM0 4h1v1h-1zM2 4h3v1h-3zM6 4h1v1h-1zM8 4h1v1h-1zM11 4h1v1h-1zM13 4h4v1h-4zM18 4h3v1h-3zM23 4h1v1h-1zM26 4h1v1h-1zM28 4h3v1h-3zM32 4h1v1h-1zM0 5h1v1h-1zM6 5h1v1h-1zM8 5h4v1h-4zM13 5h2v1h-2zM21 5h1v1h-1zM24 5h1v1h-1zM26 5h1v1h-1zM32 5h1v1h-1zM0 6h7v1h-7zM8 6h1v1h-1zM10 6h1v1h-1zM12 6h1v1h-1zM14 6h1v1h-1zM16 6h1v1h-1zM18 6h1v1h-1zM20 6h1v1h-1zM22 6h1v1h-1zM24 6h1v1h-1zM26 6h7v1h-7zM8 7h1v1h-1zM11 7h1v1h-1zM16 7h1v1h-1zM20 7h3v1h-3zM24 7h1v1h-1zM0 8h1v1h-1zM2 8h5v1h-5zM12 8h2v1h-2zM16 8h2v1h-2zM22 8h1v1h-1zM24 8h1v1h-1zM26 8h5v1h-5zM0 9h1v1h-1zM3 9h1v1h-1zM5 9h1v1h-1zM9 9h5v1h-5zM16 9h5v1h-5zM23 9h1v1h-1zM26 9h2v1h-2zM29 9h4v1h-4zM0 10h1v1h-1zM3 10h1v1h-1zM6 10h1v1h-1zM9 10h2v1h-2zM13 10h3v1h-3zM22 10h1v1h-1zM24 10h2v1h-2zM28 10h1v1h-1zM30 10h2v1h-2zM0 11h3v1h-3zM4 11h2v1h-2zM9 11h3v1h-3zM13 11h1v1h-1zM16 11h1v1h-1zM18 11h1v1h-1zM20 11h3v1h-3zM28 11h5v1h-5zM4 12h1v1h-1zM6 12h1v1h-1zM8 12h1v1h-1zM12 12h1v1h-1zM14 12h3v1h-3zM18 12h1v1h-1zM20 12h1v1h-1zM22 12h1v1h-1zM25 12h1v1h-1zM28 12h2v1h-2zM31 12h2v1h-2zM2 13h1v1h-1zM4 13h2v1h-2zM7 13h6v1h-6zM15 13h1v1h-1zM18 13h4v1h-4zM23 13h1v1h-1zM26 13h1v1h-1zM29 13h4v1h-4zM3 14h1v1h-1zM6 14h1v1h-1zM8 14h1v1h-1zM15 14h4v1h-4zM25 14h2v1h-2zM29 14h3v1h-3zM0 15h2v1h-2zM4 15h1v1h-1zM7 15h6v1h-6zM15 15h1v1h-1zM18 15h1v1h-1zM21 15h3v1h-3zM25 15h2v1h-2zM28 15h3v1h-3zM0 16h2v1h-2zM3 16h4v1h-4zM8 16h3v1h-3zM12 16h1v1h-1zM14 16h7v1h-7zM22 16h2v1h-2zM25 16h1v1h-1zM27 16h3v1h-3zM32 16h1v1h-1zM0 17h2v1h-2zM4 17h2v1h-2zM8 17h1v1h-1zM10 17h1v1h-1zM12 17h1v1h-1zM14 17h1v1h-1zM16 17h1v1h-1zM18 17h3v1h-3zM23 17h1v1h-1zM25 17h3v1h-3zM29 17h2v1h-2zM32 17h1v1h-1zM1 18h4v1h-4zM6 18h3v1h-3zM10 18h2v1h-2zM13 18h4v1h-4zM18 18h1v1h-1zM20 18h3v1h-3zM27 18h2v1h-2zM30 18h2v1h-2zM0 19h4v1h-4zM7 19h1v1h-1zM9 19h3v1h-3zM16 19h1v1h-1zM18 19h1v1h-1zM21 19h3v1h-3zM25 19h1v1h-1zM27 19h4v1h-4zM32 19h1v1h-1zM3 20h4v1h-4zM8 20h3v1h-3zM12 20h1v1h-1zM14 20h1v1h-1zM18 20h2v1h-2zM22 20h4v1h-4zM27 20h3v1h-3zM0 21h2v1h-2zM5 21h1v1h-1zM9 21h2v1h-2zM15 21h6v1h-6zM22 21h3v1h-3zM26 21h2v1h-2zM29 21h2v1h-2zM32 21h1v1h-1zM0 22h1v1h-1zM3 22h5v1h-5zM9 22h1v1h-1zM13 22h1v1h-1zM17 22h1v1h-1zM27 22h2v1h-2zM30 22h2v1h-2zM0 23h1v1h-1zM2 23h2v1h-2zM5 23h1v1h-1zM8 23h2v1h-2zM11 23h1v1h-1zM13 23h1v1h-1zM16 23h1v1h-1zM18 23h7v1h-7zM26 23h2v1h-2zM29 23h2v1h-2zM32 23h1v1h-1zM0 24h1v1h-1zM3 24h2v1h-2zM6 24h1v1h-1zM8 24h2v1h-2zM12 24h2v1h-2zM17 24h1v1h-1zM19 24h1v1h-1zM23 24h6v1h-6zM31 24h1v1h-1zM8 25h1v1h-1zM14 25h1v1h-1zM17 25h5v1h-5zM24 25h1v1h-1zM28 25h1v1h-1zM30 25h3v1h-3zM0 26h7v1h-7zM10 26h1v1h-1zM13 26h5v1h-5zM20 26h2v1h-2zM23 26h2v1h-2zM26 26h1v1h-1zM28 26h1v1h-1zM30 26h2v1h-2zM0 27h1v1h-1zM6 27h1v1h-1zM8 27h1v1h-1zM10 27h2v1h-2zM16 27h6v1h-6zM23 27h2v1h-2zM28 27h4v1h-4zM0 28h1v1h-1zM2 28h3v1h-3zM6 28h1v1h-1zM8 28h2v1h-2zM16 28h1v1h-1zM22 28h1v1h-1zM24 28h6v1h-6zM31 28h2v1h-2zM0 29h1v1h-1zM2 29h3v1h-3zM6 29h1v1h-1zM8 29h1v1h-1zM13 29h1v1h-1zM15 29h1v1h-1zM17 29h3v1h-3zM22 29h2v1h-2zM25 29h1v1h-1zM28 29h5v1h-5zM0 30h1v1h-1zM2 30h3v1h-3zM6 30h1v1h-1zM8 30h3v1h-3zM12 30h5v1h-5zM18 30h1v1h-1zM22 30h2v1h-2zM26 30h2v1h-2zM29 30h2v1h-2zM0 31h1v1h-1zM6 31h1v1h-1zM11 31h5v1h-5zM20 31h2v1h-2zM25 31h2v1h-2zM28 31h3v1h-3zM0 32h7v1h-7zM8 32h3v1h-3zM13 32h1v1h-1zM15 32h1v1h-1zM17 32h1v1h-1zM22 32h3v1h-3zM27 32h1v1h-1zM29 32h1v1h-1zM31 32h1v1h-1z'
</script>

<template>
  <div class="ask">
    <div class="qr-card">
      <svg viewBox="-3 -3 39 39" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="QR-код на промпт">
        <rect x="-3" y="-3" width="39" height="39" fill="#fff" />
        <path :d="qrPath" fill="#050505" />
      </svg>
    </div>
    <ol class="steps">
      <li><b>1</b><span>Открой ссылку или отсканируй QR и нажми «Скопировать промпт»</span></li>
      <li><b>2</b><span>Вставь в новый чат с Claude или ChatGPT</span></li>
      <li><b>3</b><span>Напиши «поехали» и отвечай на вопросы</span></li>
    </ol>
  </div>
</template>

<style scoped>
.ask { width: 100%; display: flex; align-items: center; justify-content: center; gap: 56px; }
.qr-card { padding: 16px; border-radius: 18px; background: #fff; }
.qr-card svg { width: 230px; height: 230px; display: block; }
.steps { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 22px; max-width: 460px; }
.steps li { display: flex; align-items: center; gap: 16px; }
.steps b { flex: none; width: 40px; height: 40px; border-radius: 50%; background: #ff751f; color: #050505; font-size: 22px; font-weight: 800; display: flex; align-items: center; justify-content: center; }
.steps span { font-size: 22px; font-weight: 600; line-height: 1.25; color: #f4f1ee; }
</style>
