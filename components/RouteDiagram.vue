<template>
  <svg class="diagram" viewBox="0 0 980 400" xmlns="http://www.w3.org/2000/svg" role="img"
       aria-label="Устройства дома идут через роутер: обычный трафик напрямую, выбранные сайты через туннель">
    <defs>
      <marker id="arrow-grey" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M0 0 L10 5 L0 10 z" fill="#8c8f97" />
      </marker>
      <marker id="arrow-orange" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M0 0 L10 5 L0 10 z" fill="#ff751f" />
      </marker>
    </defs>

    <!-- стрелки -->
    <line x1="246" y1="205" x2="322" y2="205" stroke="#8c8f97" stroke-width="3" marker-end="url(#arrow-grey)" />
    <line x1="590" y1="180" x2="676" y2="118" stroke="#8c8f97" stroke-width="3" marker-end="url(#arrow-grey)" />
    <line x1="590" y1="230" x2="676" y2="292" stroke="#ff751f" stroke-width="3" marker-end="url(#arrow-orange)" />

    <!-- устройства дома -->
    <rect x="10" y="125" width="236" height="160" rx="18" fill="#141416" stroke="#2c2e34" stroke-width="2" />
    <g fill="none" stroke="#c9cbd1" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round">
      <!-- ноутбук -->
      <rect x="30" y="158" width="30" height="20" rx="2" />
      <path d="M26 184 H64" />
      <!-- телефон -->
      <rect x="76" y="152" width="16" height="32" rx="4" />
      <!-- колонка -->
      <circle cx="123" cy="170" r="14" />
      <circle cx="123" cy="170" r="3" fill="#c9cbd1" />
      <!-- монитор -->
      <rect x="148" y="156" width="34" height="22" rx="2" />
      <path d="M165 178 V184 M157 184 H173" />
      <!-- телевизор -->
      <rect x="196" y="158" width="32" height="22" rx="2" />
      <path d="M204 186 H220" />
    </g>
    <text x="128" y="244" text-anchor="middle" class="label small">Устройства дома</text>

    <!-- роутер -->
    <rect x="330" y="100" width="260" height="210" rx="20" fill="#16181d" stroke="#3a3d44" stroke-width="2" />
    <g stroke="#c9cbd1" stroke-width="3" stroke-linecap="round">
      <line x1="430" y1="132" x2="418" y2="158" />
      <line x1="490" y1="132" x2="502" y2="158" />
    </g>
    <rect x="410" y="158" width="100" height="30" rx="8" fill="#2a2d34" stroke="#c9cbd1" stroke-width="2.5" />
    <circle cx="438" cy="173" r="3.5" fill="#ff751f" />
    <circle cx="460" cy="173" r="3.5" fill="#ff751f" />
    <circle cx="482" cy="173" r="3.5" fill="#ff751f" />
    <text x="460" y="236" text-anchor="middle" class="label">Роутер</text>
    <text x="460" y="272" text-anchor="middle" class="label sub">Forkop / Podkop</text>

    <!-- обычный трафик -->
    <rect x="684" y="30" width="286" height="150" rx="18" fill="#141416" stroke="#8c8f97" stroke-width="2" />
    <g fill="none" stroke="#e8e8ea" stroke-width="2.5">
      <circle cx="827" cy="66" r="22" />
      <ellipse cx="827" cy="66" rx="9" ry="22" />
      <path d="M805 66 H849 M809 55 H845 M809 77 H845" />
    </g>
    <text x="827" y="124" text-anchor="middle" class="label">Обычный трафик</text>
    <text x="827" y="156" text-anchor="middle" class="label">напрямую</text>

    <!-- выбранные сайты -->
    <rect x="684" y="222" width="286" height="150" rx="18" fill="#ff751f" />
    <g>
      <path d="M827 236 L846 243 V262 C846 274 838 282 827 287 C816 282 808 274 808 262 V243 Z" fill="none" stroke="#050505" stroke-width="3" stroke-linejoin="round" />
      <rect x="820" y="259" width="14" height="12" rx="2" fill="#050505" />
      <path d="M823 259 V255 a4 4 0 0 1 8 0 V259" fill="none" stroke="#050505" stroke-width="2.5" />
    </g>
    <text x="827" y="318" text-anchor="middle" class="label dark">Выбранные сайты</text>
    <text x="827" y="350" text-anchor="middle" class="label dark">через туннель</text>
  </svg>
</template>

<style scoped>
.diagram {
  width: 100%;
  height: auto;
  display: block;
}
.label {
  font-family: 'Onest', system-ui, sans-serif;
  font-size: 26px;
  font-weight: 700;
  fill: #f4f1ee;
}
.label.small {
  font-size: 23px;
}
.label.sub {
  font-size: 24px;
  font-weight: 500;
  fill: #c9cbd1;
}
.label.dark {
  fill: #050505;
}
</style>
