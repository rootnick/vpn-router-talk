<template>
  <svg class="diagram" viewBox="0 0 980 340" xmlns="http://www.w3.org/2000/svg" role="img"
       aria-label="Forkop раскладывает сайты: банк и Avito напрямую, YouTube, Claude и Telegram через VPN">
    <defs>
      <marker id="fs-grey" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M0 0 L10 5 L0 10 z" fill="#8c8f97" />
      </marker>
      <marker id="fs-or" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M0 0 L10 5 L0 10 z" fill="#ff751f" />
      </marker>
    </defs>

    <!-- линии от сайтов к Forkop -->
    <line x1="246" y1="58"  x2="364" y2="120" stroke="#ff751f" stroke-width="2.5" marker-end="url(#fs-or)" />
    <line x1="246" y1="114" x2="364" y2="145" stroke="#8c8f97" stroke-width="2.5" marker-end="url(#fs-grey)" />
    <line x1="246" y1="170" x2="364" y2="170" stroke="#ff751f" stroke-width="2.5" marker-end="url(#fs-or)" />
    <line x1="246" y1="226" x2="364" y2="195" stroke="#8c8f97" stroke-width="2.5" marker-end="url(#fs-grey)" />
    <line x1="246" y1="282" x2="364" y2="220" stroke="#ff751f" stroke-width="2.5" marker-end="url(#fs-or)" />

    <!-- сайты -->
    <g class="chips">
      <rect x="10" y="36"  width="232" height="44" rx="22" />
      <rect x="10" y="92"  width="232" height="44" rx="22" />
      <rect x="10" y="148" width="232" height="44" rx="22" />
      <rect x="10" y="204" width="232" height="44" rx="22" />
      <rect x="10" y="260" width="232" height="44" rx="22" />
    </g>
    <circle cx="36" cy="58"  r="6" fill="#ff751f" />
    <circle cx="36" cy="114" r="6" fill="#8c8f97" />
    <circle cx="36" cy="170" r="6" fill="#ff751f" />
    <circle cx="36" cy="226" r="6" fill="#8c8f97" />
    <circle cx="36" cy="282" r="6" fill="#ff751f" />
    <text x="56" y="67"  class="site">YouTube</text>
    <text x="56" y="123" class="site">Банк</text>
    <text x="56" y="179" class="site">Claude</text>
    <text x="56" y="235" class="site">Avito</text>
    <text x="56" y="291" class="site">Telegram</text>

    <!-- Forkop -->
    <rect x="370" y="50" width="240" height="240" rx="22" fill="#16181d" stroke="#ff751f" stroke-width="2.5" />
    <g stroke="#c9cbd1" stroke-width="3" stroke-linecap="round" fill="none">
      <path d="M430 96 H520" /><path d="M430 116 H500" /><path d="M430 136 H510" />
      <path d="M416 96 l4 4 l7 -8 M416 116 l4 4 l7 -8 M416 136 l4 4 l7 -8" stroke="#ff751f" />
    </g>
    <text x="490" y="196" text-anchor="middle" class="label big">Forkop</text>
    <text x="490" y="232" text-anchor="middle" class="label sub">смотрит в правила</text>
    <text x="490" y="260" text-anchor="middle" class="label sub">и выбирает путь</text>

    <!-- пути -->
    <line x1="614" y1="130" x2="732" y2="92"  stroke="#8c8f97" stroke-width="3" marker-end="url(#fs-grey)" />
    <line x1="614" y1="210" x2="732" y2="248" stroke="#ff751f" stroke-width="3" marker-end="url(#fs-or)" />

    <rect x="738" y="40" width="232" height="104" rx="18" fill="#141416" stroke="#8c8f97" stroke-width="2" />
    <text x="854" y="86"  text-anchor="middle" class="label">Напрямую</text>
    <text x="854" y="118" text-anchor="middle" class="label sub">Банк, Avito</text>

    <rect x="738" y="196" width="232" height="104" rx="18" fill="#ff751f" />
    <text x="854" y="234" text-anchor="middle" class="label dark">Через VPN</text>
    <text x="854" y="263" text-anchor="middle" class="label sub dark">YouTube, Claude,</text>
    <text x="854" y="285" text-anchor="middle" class="label sub dark">Telegram</text>
  </svg>
</template>

<style scoped>
.diagram { width: 100%; height: auto; display: block; }
.chips rect { fill: #141416; stroke: #2c2e34; stroke-width: 2; }
.site { font-family: 'Onest', system-ui, sans-serif; font-size: 24px; font-weight: 700; fill: #f4f1ee; }
.label { font-family: 'Onest', system-ui, sans-serif; font-size: 26px; font-weight: 700; fill: #f4f1ee; }
.label.big { font-size: 36px; font-weight: 800; }
.label.sub { font-size: 19px; font-weight: 500; fill: #c9cbd1; }
.label.dark { fill: #050505; }
.label.sub.dark { fill: #050505; font-weight: 600; }
</style>
