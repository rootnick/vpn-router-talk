<script setup lang="ts">
const qrPath = 'M0 0h7v1h-7zM9 0h3v1h-3zM16 0h2v1h-2zM23 0h1v1h-1zM26 0h7v1h-7zM0 1h1v1h-1zM6 1h1v1h-1zM10 1h2v1h-2zM16 1h2v1h-2zM19 1h3v1h-3zM24 1h1v1h-1zM26 1h1v1h-1zM32 1h1v1h-1zM0 2h1v1h-1zM2 2h3v1h-3zM6 2h1v1h-1zM8 2h1v1h-1zM10 2h1v1h-1zM13 2h3v1h-3zM21 2h2v1h-2zM24 2h1v1h-1zM26 2h1v1h-1zM28 2h3v1h-3zM32 2h1v1h-1zM0 3h1v1h-1zM2 3h3v1h-3zM6 3h1v1h-1zM10 3h1v1h-1zM14 3h1v1h-1zM16 3h4v1h-4zM22 3h1v1h-1zM24 3h1v1h-1zM26 3h1v1h-1zM28 3h3v1h-3zM32 3h1v1h-1zM0 4h1v1h-1zM2 4h3v1h-3zM6 4h1v1h-1zM8 4h1v1h-1zM11 4h3v1h-3zM15 4h2v1h-2zM18 4h4v1h-4zM23 4h1v1h-1zM26 4h1v1h-1zM28 4h3v1h-3zM32 4h1v1h-1zM0 5h1v1h-1zM6 5h1v1h-1zM8 5h3v1h-3zM12 5h1v1h-1zM19 5h2v1h-2zM26 5h1v1h-1zM32 5h1v1h-1zM0 6h7v1h-7zM8 6h1v1h-1zM10 6h1v1h-1zM12 6h1v1h-1zM14 6h1v1h-1zM16 6h1v1h-1zM18 6h1v1h-1zM20 6h1v1h-1zM22 6h1v1h-1zM24 6h1v1h-1zM26 6h7v1h-7zM9 7h1v1h-1zM11 7h1v1h-1zM14 7h2v1h-2zM17 7h2v1h-2zM21 7h1v1h-1zM23 7h2v1h-2zM1 8h1v1h-1zM4 8h1v1h-1zM6 8h1v1h-1zM8 8h3v1h-3zM14 8h4v1h-4zM19 8h4v1h-4zM24 8h2v1h-2zM27 8h2v1h-2zM30 8h1v1h-1zM0 9h1v1h-1zM2 9h3v1h-3zM7 9h1v1h-1zM9 9h1v1h-1zM11 9h1v1h-1zM14 9h1v1h-1zM16 9h1v1h-1zM18 9h1v1h-1zM21 9h1v1h-1zM23 9h1v1h-1zM25 9h1v1h-1zM29 9h3v1h-3zM0 10h2v1h-2zM5 10h7v1h-7zM13 10h1v1h-1zM17 10h1v1h-1zM21 10h1v1h-1zM23 10h1v1h-1zM25 10h2v1h-2zM29 10h1v1h-1zM31 10h1v1h-1zM1 11h5v1h-5zM8 11h1v1h-1zM11 11h1v1h-1zM13 11h3v1h-3zM17 11h2v1h-2zM20 11h2v1h-2zM23 11h3v1h-3zM31 11h1v1h-1zM1 12h1v1h-1zM4 12h1v1h-1zM6 12h3v1h-3zM10 12h2v1h-2zM14 12h1v1h-1zM16 12h1v1h-1zM18 12h5v1h-5zM24 12h1v1h-1zM26 12h1v1h-1zM28 12h2v1h-2zM31 12h1v1h-1zM2 13h4v1h-4zM8 13h1v1h-1zM15 13h1v1h-1zM17 13h1v1h-1zM19 13h2v1h-2zM22 13h2v1h-2zM29 13h1v1h-1zM0 14h1v1h-1zM6 14h3v1h-3zM10 14h1v1h-1zM12 14h1v1h-1zM14 14h1v1h-1zM17 14h2v1h-2zM20 14h1v1h-1zM22 14h2v1h-2zM25 14h3v1h-3zM30 14h2v1h-2zM2 15h1v1h-1zM9 15h1v1h-1zM14 15h1v1h-1zM19 15h3v1h-3zM23 15h4v1h-4zM29 15h1v1h-1zM3 16h1v1h-1zM6 16h3v1h-3zM11 16h4v1h-4zM21 16h2v1h-2zM26 16h1v1h-1zM28 16h1v1h-1zM31 16h1v1h-1zM2 17h1v1h-1zM4 17h2v1h-2zM13 17h2v1h-2zM16 17h2v1h-2zM23 17h1v1h-1zM29 17h3v1h-3zM0 18h1v1h-1zM3 18h1v1h-1zM5 18h4v1h-4zM10 18h1v1h-1zM12 18h2v1h-2zM17 18h1v1h-1zM20 18h2v1h-2zM23 18h2v1h-2zM27 18h1v1h-1zM29 18h1v1h-1zM31 18h1v1h-1zM4 19h2v1h-2zM10 19h1v1h-1zM12 19h2v1h-2zM15 19h2v1h-2zM18 19h1v1h-1zM21 19h2v1h-2zM24 19h1v1h-1zM26 19h2v1h-2zM32 19h1v1h-1zM5 20h4v1h-4zM11 20h6v1h-6zM18 20h1v1h-1zM20 20h4v1h-4zM26 20h1v1h-1zM28 20h2v1h-2zM0 21h1v1h-1zM4 21h1v1h-1zM8 21h1v1h-1zM11 21h1v1h-1zM13 21h1v1h-1zM15 21h2v1h-2zM18 21h1v1h-1zM20 21h2v1h-2zM23 21h1v1h-1zM25 21h1v1h-1zM27 21h1v1h-1zM29 21h1v1h-1zM31 21h1v1h-1zM2 22h2v1h-2zM5 22h4v1h-4zM15 22h1v1h-1zM18 22h1v1h-1zM20 22h1v1h-1zM22 22h3v1h-3zM27 22h2v1h-2zM30 22h2v1h-2zM4 23h2v1h-2zM7 23h1v1h-1zM9 23h1v1h-1zM11 23h2v1h-2zM19 23h1v1h-1zM21 23h1v1h-1zM23 23h2v1h-2zM26 23h3v1h-3zM31 23h2v1h-2zM0 24h5v1h-5zM6 24h2v1h-2zM10 24h2v1h-2zM13 24h1v1h-1zM16 24h1v1h-1zM20 24h2v1h-2zM24 24h6v1h-6zM31 24h1v1h-1zM8 25h1v1h-1zM12 25h2v1h-2zM16 25h3v1h-3zM24 25h1v1h-1zM28 25h1v1h-1zM30 25h2v1h-2zM0 26h7v1h-7zM9 26h1v1h-1zM14 26h2v1h-2zM18 26h1v1h-1zM20 26h3v1h-3zM24 26h1v1h-1zM26 26h1v1h-1zM28 26h2v1h-2zM0 27h1v1h-1zM6 27h1v1h-1zM11 27h2v1h-2zM14 27h3v1h-3zM18 27h4v1h-4zM24 27h1v1h-1zM28 27h1v1h-1zM32 27h1v1h-1zM0 28h1v1h-1zM2 28h3v1h-3zM6 28h1v1h-1zM8 28h2v1h-2zM13 28h2v1h-2zM19 28h4v1h-4zM24 28h6v1h-6zM31 28h2v1h-2zM0 29h1v1h-1zM2 29h3v1h-3zM6 29h1v1h-1zM9 29h2v1h-2zM16 29h3v1h-3zM21 29h1v1h-1zM23 29h1v1h-1zM26 29h6v1h-6zM0 30h1v1h-1zM2 30h3v1h-3zM6 30h1v1h-1zM9 30h2v1h-2zM12 30h3v1h-3zM18 30h1v1h-1zM24 30h1v1h-1zM26 30h5v1h-5zM0 31h1v1h-1zM6 31h1v1h-1zM8 31h1v1h-1zM11 31h1v1h-1zM13 31h3v1h-3zM17 31h2v1h-2zM20 31h3v1h-3zM24 31h3v1h-3zM0 32h7v1h-7zM10 32h1v1h-1zM15 32h1v1h-1zM20 32h5v1h-5zM29 32h1v1h-1zM32 32h1v1h-1z'
</script>

<template>
  <div class="final">
    <div class="qr-card">
      <svg viewBox="-3 -3 39 39" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="QR-код презентации">
        <rect x="-3" y="-3" width="39" height="39" fill="#fff" />
        <path :d="qrPath" fill="#050505" />
      </svg>
      <span class="qr-url">rootnick.github.io/vpn-router-talk</span>
    </div>
  </div>
</template>

<style scoped>
.final {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 56px;
}
.qr-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 16px 16px 12px;
  border-radius: 18px;
  background: #fff;
}
.qr-card svg {
  width: 350px;
  height: 350px;
  display: block;
}
.qr-url {
  font-size: 13px;
  font-weight: 600;
  color: #050505;
}
</style>
