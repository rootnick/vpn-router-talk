<template>
  <svg class="diagram" viewBox="0 0 980 340" xmlns="http://www.w3.org/2000/svg" role="img"
       aria-label="Телефон с приложением Tailscale связан туннелем с роутером родителей">
    <defs>
      <marker id="arrow-or" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M0 0 L10 5 L0 10 z" fill="#ff751f" />
      </marker>
    </defs>

    <!-- туннель в обе стороны -->
    <line x1="266" y1="150" x2="354" y2="150" stroke="#ff751f" stroke-width="3" marker-start="url(#arrow-or)" marker-end="url(#arrow-or)" />
    <line x1="626" y1="150" x2="714" y2="150" stroke="#ff751f" stroke-width="3" marker-start="url(#arrow-or)" marker-end="url(#arrow-or)" />

    <!-- ты -->
    <rect x="10" y="60" width="250" height="180" rx="18" fill="#141416" stroke="#2c2e34" stroke-width="2" />
    <g fill="none" stroke="#c9cbd1" stroke-width="2.5" stroke-linecap="round">
      <rect x="118" y="78" width="34" height="62" rx="8" />
      <path d="M130 130 H140" />
    </g>
    <text x="135" y="182" text-anchor="middle" class="label">Ты</text>
    <text x="135" y="212" text-anchor="middle" class="label sub">приложение Tailscale</text>

    <!-- Tailscale -->
    <rect x="360" y="85" width="260" height="130" rx="18" fill="#16181d" stroke="#ff751f" stroke-width="2.5" />
    <path d="M483 120 v-7 a7 7 0 0 1 14 0 v7" fill="none" stroke="#ff751f" stroke-width="3" />
    <rect x="477" y="120" width="26" height="20" rx="4" fill="#ff751f" />
    <text x="490" y="176" text-anchor="middle" class="label">Tailscale</text>
    <text x="490" y="202" text-anchor="middle" class="label sub tiny">ссылка выше создаёт сеть</text>

    <!-- роутер родителей -->
    <rect x="720" y="60" width="250" height="180" rx="18" fill="#141416" stroke="#2c2e34" stroke-width="2" />
    <g stroke="#c9cbd1" stroke-width="3" stroke-linecap="round">
      <line x1="822" y1="82" x2="812" y2="104" />
      <line x1="868" y1="82" x2="878" y2="104" />
    </g>
    <rect x="800" y="104" width="90" height="28" rx="8" fill="#2a2d34" stroke="#c9cbd1" stroke-width="2.5" />
    <circle cx="824" cy="118" r="3.5" fill="#ff751f" />
    <circle cx="845" cy="118" r="3.5" fill="#ff751f" />
    <circle cx="866" cy="118" r="3.5" fill="#ff751f" />
    <text x="845" y="182" text-anchor="middle" class="label small">Роутер родителей</text>
    <text x="845" y="212" text-anchor="middle" class="label sub">OpenWrt + Forkop</text>

    <text x="490" y="300" text-anchor="middle" class="label strong">Звонят «не работает» — открываю их роутер и правлю</text>
  </svg>
</template>

<style scoped>
.diagram { width: 100%; height: auto; display: block; }
.label { font-family: 'Onest', system-ui, sans-serif; font-size: 26px; font-weight: 700; fill: #f4f1ee; }
.label.small { font-size: 23px; }
.label.sub { font-size: 19px; font-weight: 500; fill: #c9cbd1; }
.label.tiny { font-size: 16px; }
.label.strong { font-size: 23px; font-weight: 600; fill: #ff751f; }
</style>
