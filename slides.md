---
theme: none
title: Как перестать переключать VPN
colorSchema: dark
aspectRatio: 16/9
canvasWidth: 980
transition: fade
layout: cover
line1: Как перестать
line2: переключать VPN
---

---
layout: picture
image: /img/slide-02.jpg
---

---
layout: picture
image: /img/slide-03.jpg
---

---
layout: picture
image: /img/slide-04.jpg
---

---
layout: picture
image: /img/router-call.jpg
---
---
layout: shot
heading: "Что такое openWRT"
image: /img/slide-05.png
caption: "Открытая прошивка для роутеров"
fit: crop
---

---
layout: shot
heading: "Что такое openWRT"
link: https://toh.openwrt.org/
image: /img/slide-06.jpg
note: "Зайди, найди свою модель и проверь ревизию: от неё зависит, можно ли прошивать"
---

---
layout: shot
heading: "Что такое openWRT"
image: /img/slide_07.png
caption: "Множество дополнительных пакетов"
fit: crop
---

---
layout: shot
heading: "Почему не Keenetic или Mikrotik?"
image: /img/slide-08.jpg
---

---
layout: shot
heading: "Как не окирпичить?"
image: /img/slide-11.jpg
---

---
layout: shot
heading: "Как не окирпичить?"
image: /img/slide-12.png
fit: crop
---

---
layout: shot
heading: "Мой роутер: Routerich AX3000"
image: /img/slide-09.png
link: https://routerich.ru/
---

---
layout: shot
heading: "Мой роутер: Routerich AX3000"
image: /img/slide-10.png
fit: crop
---

---
layout: shot
heading: "Что такое Forkop"
caption: "Программа на роутере, которая сама решает, куда пустить трафик"
note: "Forkop — форк проекта Podkop. Открытый код, работает на sing‑box"
---

<ForkopSort />

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
wide: true
---

<RouteDiagram />

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-14.png
note: "Система → ПО: установи ttyd и luci-app-ttyd, это терминал роутера в браузере"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-15.png
note: "Службы → Терминал, логин root, пароль от роутера"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-16.png
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-17.png
link: https://ushan0v.github.io/forkop/
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-18.png
note: "В терминале выполни: sh <(wget -O - https://raw.githubusercontent.com/ushan0v/forkop/main/install.sh)"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-19.png
note: "Службы → Forkop Секции добавить: имя Direct_RU, действие Bypass"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-20.png
note: "Условия: домены .ru, .рф, .su, .by и встроенный список RU Only"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-21.png
note: "Вторая секция Main: действие Connection, выбери свой туннель"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-22.png
note: "Условия: 0.0.0.0/0, то есть весь остальной трафик"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-23.png
note: "Правила идут сверху вниз: Direct_RU выше Main"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-24.png
note: "Статус → Запустить, потом Запустить диагностику"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-26.png
link: https://ipleak.net/
note: "Открой ipleak.net: адрес должен быть адресом VPN"
---

---
layout: shot
heading: "VPN на роутере: умная маршрутизация"
image: /img/slide-27.jpg
---

---
layout: shot
heading: "Что-то случилось"
image: /img/slide-28.jpg
---

---
layout: shot
heading: "Отдельный маршрут"
caption: "Даём компьютеру второй IP-адрес"
---

<AliasCommand />

---
layout: shot
heading: "Отдельный маршрут"
image: /img/slide-30.png
note: "qBittorrent → Advanced → адрес для привязки: 192.168.1.181"
---

---
layout: shot
heading: "Отдельный маршрут"
image: /img/slide-31.png
note: "Новая секция Direct_TRN. Действие: Bypass. Вкладка «Условия» → «Весь трафик устройств»: 192.168.1.181"
---

---
layout: shot
heading: "Отдельный маршрут"
image: /img/slide-32.png
---

---
layout: shot
heading: "Отдельный маршрут"
image: /img/slide-33.png
note: "Настройки → Торренты напрямую: торрент-трафик идёт мимо прокси"
---

---
layout: shot
heading: "Отдельный маршрут"
---

```sh {lines:true}
#!/bin/sh
# 181 морозов виртуальный порт
# Поднимает виртуальный IP 192.168.1.181 на en0 и держит его живым.

IF="en0"
IP="192.168.1.181"
MASK="255.255.255.0"

# ждём появления интерфейса (до ~60 сек)
i=0
while ! /sbin/ifconfig "$IF" >/dev/null 2>&1 && [ $i -lt 30 ]; do
  sleep 2
  i=$((i+1))
done

# возвращаем алиас, если macOS его сбросила
while true; do
  if ! /sbin/ifconfig "$IF" 2>/dev/null | /usr/bin/grep -q "inet $IP "; then
    /sbin/ifconfig "$IF" alias "$IP" "$MASK"
  fi
  sleep 10
done
```
---
layout: picture
image: /img/slide-35.jpg
---

---
layout: picture
image: /img/slide-36.jpg
---

---
layout: picture
image: /img/parents-no-youtube.jpg
---

---
layout: shot
heading: "Родители: удалённый доступ"
---

<RemoteDiagram />

---
layout: picture
image: /img/slide-37.jpg
---

---
layout: shot
heading: "Спроси у Claude"
link: https://rootnick.github.io/vpn-router-talk/prompt.html
note: "Claude не видит твой роутер: команды выполняешь ты и присылаешь результат. Ключи и подписки не отправляй."
---

<AskSlide />

---
layout: shot
---

<FinalSlide />

---
layout: thanks
---
