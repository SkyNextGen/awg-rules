# 📊 Отчёт сборки правил AWG

## 🧭 Общая информация

> 🕒 **Сборка:** 25.12.2026, 03:21 МСК  
> 📦 **Репозиторий:** SkyNextGen/awg-rules  
> 📄 **Файлы:** `dist/routing.json`, `dist/routing.srs` и `dist/routing.txt`  
> 🗓 **Расписание:** ежедневно, 04:30 МСК; также вручную и после изменения кода/настроек  
> 🔄 **Сравнение со сборкой:** 24.12.2026, 03:29 МСК

---

## 🧮 Итог сборки

| Показатель | Всего | Добавлено / удалено |
|---|---:|---|
| Доменные правила | 4493 | +1 / -0 |
| IPv4-префиксы | 1145 | +0 / -0 |
| IPv6-префиксы | 791 | +0 / -0 |

Другие доменные условия (keyword/regexp): **8**. Они также учитываются в списке изменений.

**Обрезка SRS:** НЕТ. Проверены допустимые размеры, сети и обратное преобразование JSON → SRS → JSON.

Изменения показывают записи правил: укрупнение CIDR или замена поддоменов одним suffix может изменить счётчики без потери покрытия.

## 🚦 Статус

### ✅ Сборка завершена

### 📄 NDMS / routing.txt

Домены: **4491**, IPv4: **1145**, IPv6: **791**.
Точные домены становятся суффиксами: **90** исходных правил. Исключены правила с протоколами/портами: **4**; keyword/regexp: **8**. Оба формата собраны из одного снимка источников.

### 💬 WhatsApp / свежий DNS CDN

Проверено имён: **2269**; с публичными адресами: **1460**. Наблюдалось IP: **1882** (IPv4: 1181, IPv6: 701).

Пропущено запросов: **0**; ответов резервного Cloudflare: **0**. 

Google Public DNS и резервный Cloudflare через DoH используются только при сборке. DNS роутера не меняется. Точные адреса узлов вне ASN Meta входят в общие IP-правила SRS и TXT. TTL и ответы сохранены в `whatsapp-dns.json`; старые DNS-адреса при ошибке не подмешиваются.

### ⚠️ Предупреждения

- У ITDog успешная сборка IP-подсетей №49456711806 завершилась 15.12.2026, 06:39 МСК (9 дней 20 ч 41 мин назад). Последняя попытка завершилась ошибкой. Сами списки проверяются отдельно.

### ℹ️ Постоянные ограничения

- WhatsApp: свежие BGP/geofeed Meta и DNS известных CDN-узлов не гарантируют все региональные адреса. Корпоративные сети Meta не подтверждены как необходимые медиасети. DNS-адреса меняются; рабочая загрузка файлов проверяется на устройстве.
- Discord: голосовые IP меняются; покрытие IPv6 для UDP 19000–20000 не подтверждено. Общие подсети ограничены UDP-портами. Точные DNS-адреса CDN ограничены TCP/UDP 443, но тоже могут обслуживать другие сайты. ECH скрывает имя; DNS при сборке не гарантирует все региональные IP.

## 📌 Сводка источников

| Источник | Уникальных записей до объединения | Добавлено / удалено |
|---|---:|---|
| BGP:AS11807 | 4 | +0 / -0 |
| BGP:AS211157 | 3 | +0 / -0 |
| BGP:AS32934 | 36 | +0 / -0 |
| BGP:AS44907 | 2 | +0 / -0 |
| BGP:AS54115 | 3 | +0 / -0 |
| BGP:AS59930 | 3 | +0 / -0 |
| BGP:AS62014 | 4 | +0 / -0 |
| BGP:AS62041 | 6 | +0 / -0 |
| BGP:AS63293 | 86 | +0 / -0 |
| Custom:discord:scoped-udp | 1 | +0 / -0 |
| Discord:cdn-dns:https | 10 | +0 / -0 |
| ITDog:discord:scoped-udp | 2 | +0 / -0 |
| ITDog:service:discord | 20 | +0 / -0 |
| ITDog:service:telegram | 20 | +0 / -0 |
| ITDog:service:whatsapp | 18 | +0 / -0 |
| Meta:ITDog-IPv4 | 81 | +0 / -0 |
| Meta:ITDog-IPv6 | 45 | +0 / -0 |
| Meta:Loyalsoldier | 125 | +0 / -0 |
| Meta:MetaCubeX | 125 | +3 / -3 |
| Meta:geofeed | 353 | +0 / -0 |
| Meta:geofeed-corp | 153 | +0 / -0 |
| WhatsApp:cdn-dns | 1879 | +34 / -36 |
| WhatsApp:cdn-hosts | 2269 | +0 / -0 |
| custom-domains.txt | 91 | +0 / -0 |
| custom-ip-cidrs.txt | 23 | +0 / -0 |
| itdog | 1181 | +0 / -0 |
| telegram:official-cidr | 11 | +0 / -0 |
| v2fly:anthropic | 21 | +0 / -0 |
| v2fly:autodesk | 558 | +0 / -0 |
| v2fly:canva | 6 | +0 / -0 |
| v2fly:category-ai-!cn | 254 | +12 / -9 |
| v2fly:category-ai-chat-!cn | 254 | +12 / -9 |
| v2fly:category-ai-cn | 140 | +0 / -0 |
| v2fly:category-ai-ru | 14 | +0 / -0 |
| v2fly:deepseek | 2 | +0 / -0 |
| v2fly:discord | 28 | +0 / -0 |
| v2fly:doubao | 33 | +0 / -0 |
| v2fly:facebook | 397 | +0 / -0 |
| v2fly:google | 1139 | +12 / -9 |
| v2fly:google-deepmind | 61 | +12 / -9 |
| v2fly:google-gemini | 61 | +12 / -9 |
| v2fly:google-play | 10 | +0 / -0 |
| v2fly:googlefcm | 12 | +0 / -0 |
| v2fly:hdrezka | 16 | +0 / -0 |
| v2fly:instagram | 74 | +0 / -0 |
| v2fly:jetbrains | 25 | +0 / -0 |
| v2fly:kinopub | 19 | +0 / -0 |
| v2fly:mega | 7 | +0 / -0 |
| v2fly:meta | 559 | +0 / -0 |
| v2fly:microsoft | 765 | +0 / -0 |
| v2fly:microsoft-dev | 80 | +0 / -0 |
| v2fly:netflix | 28 | +0 / -0 |
| v2fly:nexusmods | 2 | +0 / -0 |
| v2fly:notion | 7 | +0 / -0 |
| v2fly:nvidia | 66 | +0 / -0 |
| v2fly:openai | 30 | +0 / -0 |
| v2fly:patreon | 4 | +0 / -0 |
| v2fly:perplexity | 5 | +0 / -0 |
| v2fly:playstation | 5 | +0 / -0 |
| v2fly:protonmail | 9 | +0 / -0 |
| v2fly:rutracker | 9 | +0 / -0 |
| v2fly:signal | 8 | +0 / -0 |
| v2fly:sony | 120 | +0 / -0 |
| v2fly:soundcloud | 3 | +0 / -0 |
| v2fly:spotify | 28 | +0 / -0 |
| v2fly:telegram | 21 | +0 / -0 |
| v2fly:threads | 2 | +0 / -0 |
| v2fly:tiktok | 40 | +0 / -0 |
| v2fly:tmdb | 4 | +0 / -0 |
| v2fly:twitter | 24 | +0 / -0 |
| v2fly:ubisoft | 31 | +0 / -0 |
| v2fly:unity | 11 | +0 / -0 |
| v2fly:wbgames | 6 | +0 / -0 |
| v2fly:whatsapp | 11 | +0 / -0 |
| v2fly:youtube | 179 | +0 / -0 |

Записи разных источников могут пересекаться, поэтому сумма строк этой таблицы не равна итоговому числу правил. Для нового формата источников первый запуск сохраняет базу сравнения.

## 📈 Тренд за последние успешные запуски

Использовано запусков: **7 из 7**. Сравнение выполняется с предыдущей успешной сборкой, включая ручные запуски.

| Показатель | Среднее | Δ к прошлой |
|---|---:|---:|
| Домены | 4489.9 | +1 |
| IPv4 | 1145.0 | +0 |
| IPv6 | 791.0 | +0 |

| Сборка (МСК) | Домены | IPv4 | IPv6 |
|---|---:|---:|---:|
| 19.12.2026, 23:46 МСК | 4484 | 1145 | 791 |
| 20.12.2026, 02:10 МСК | 4484 | 1145 | 791 |
| 21.12.2026, 02:40 МСК | 4492 | 1145 | 791 |
| 22.12.2026, 05:13 МСК | 4492 | 1145 | 791 |
| 23.12.2026, 03:34 МСК | 4492 | 1145 | 791 |
| 24.12.2026, 03:29 МСК | 4492 | 1145 | 791 |
| 25.12.2026, 03:21 МСК | 4493 | 1145 | 791 |

## 🌐 BGP и fallback

| ASN | Источник | Префиксов до общего объединения | Получено (МСК) |
|---|---|---:|---|
| AS11807 | RIPEstat | 4 | 25.12.2026, 03:21 МСК |
| AS32934 | RIPEstat | 36 | 25.12.2026, 03:21 МСК |
| AS44907 | RIPEstat | 2 | 25.12.2026, 03:21 МСК |
| AS54115 | RIPEstat | 3 | 25.12.2026, 03:21 МСК |
| AS59930 | RIPEstat | 3 | 25.12.2026, 03:21 МСК |
| AS62014 | RIPEstat | 4 | 25.12.2026, 03:21 МСК |
| AS62041 | RIPEstat | 6 | 25.12.2026, 03:21 МСК |
| AS63293 | RIPEstat | 86 | 25.12.2026, 03:21 МСК |
| AS211157 | RIPEstat | 3 | 25.12.2026, 03:21 МСК |

## 🔐 SHA256

- `routing.json`: `daaa7c0b8ca45cefac348d18f62bd6e833f5936f35dd4f740ff4a9c7f1cbc805`
- `routing.srs`: `629efe5d40cb1be759cf342530117b5668796e11c8250825f977fdd438b36b31`
- `routing.txt`: `eda71d361fbc484b8160558e6ad9e3e14223d867916c768db6d21dc8ab1302f2`

<details>
<summary>🔄 Изменения — первые 20 записей в каждой группе</summary>

### domains

**➕ Добавлено: 1**

- `domain_suffix:ai.dev`

**➖ Удалено: 0**

- —

### scoped_udp

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### scoped_https

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### ipv4

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### ipv6

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS11807

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS211157

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS32934

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS44907

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS54115

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS59930

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS62014

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS62041

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### BGP:AS63293

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Custom:discord:scoped-udp

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Discord:cdn-dns:https

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### ITDog:discord:scoped-udp

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### ITDog:service:discord

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### ITDog:service:telegram

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### ITDog:service:whatsapp

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Meta:ITDog-IPv4

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Meta:ITDog-IPv6

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Meta:Loyalsoldier

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Meta:MetaCubeX

**➕ Добавлено: 3**

- `2a03:2887:ff05::/48`
- `2a03:2887:ff06::/47`
- `2a03:2887:ff40::/46`

**➖ Удалено: 3**

- `2a03:2887:ff04::/46`
- `2a03:2887:ff41::/48`
- `2a03:2887:ff42::/47`

### Meta:geofeed

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### Meta:geofeed-corp

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### WhatsApp:cdn-dns

**➕ Добавлено: 34**

- `157.240.254.202/32`
- `157.240.254.60/31`
- `157.240.254.7/32`
- `2a03:2880:f082:108:face:b00c:0:3/128`
- `2a03:2880:f082:1ca:face:b00c:0:69e0/128`
- `2a03:2880:f23b:c7:face:b00c:0:167/128`
- `2a03:2880:f275:1c6:face:b00c:0:7260/128`
- `2a03:2880:f322:120:face:b00c:0:167/128`
- `2a03:2880:f32a:120:face:b00c:0:167/128`
- `2a03:2880:f36b:120:face:b00c:0:167/128`
- `2a03:2880:f38a:120:face:b00c:0:167/128`
- `2a03:2880:f38a:121:face:b00c:0:7260/128`
- `2a03:2880:f38a:195:face:b00c:0:4619/128`
- `2a03:2880:f38a:196:face:b00c:0:69e0/128`
- `2a03:2880:f38a:1:face:b00c:0:25de/128`
- `2a03:2880:f38a:80:face:b00c:0:3/128`
- `2a03:2880:f38a:8d:face:b00c:0:2/128`
- `57.144.143.32/32`
- `57.144.155.32/32`
- `57.144.20.141/32`
- … ещё 14; полный список в `dist/report.json`.

**➖ Удалено: 36**

- `157.240.254.60/32`
- `163.70.131.60/32`
- `163.70.151.60/32`
- `2a03:2880:f333:120:face:b00c:0:167/128`
- `2a03:2880:f346:120:face:b00c:0:167/128`
- `2a03:2880:f354:120:face:b00c:0:167/128`
- `2a03:2880:f367:120:face:b00c:0:167/128`
- `2a03:2880:f36c:120:face:b00c:0:167/128`
- `2a03:2880:f36c:121:face:b00c:0:7260/128`
- `2a03:2880:f36c:195:face:b00c:0:4619/128`
- `2a03:2880:f36c:196:face:b00c:0:69e0/128`
- `2a03:2880:f36c:1:face:b00c:0:25de/128`
- `2a03:2880:f36c:80:face:b00c:0:3/128`
- `2a03:2880:f36c:8d:face:b00c:0:2/128`
- `2a03:2880:f37f:120:face:b00c:0:167/128`
- `2a03:2880:f38c:121:face:b00c:0:7260/128`
- `2a03:2880:f38c:196:face:b00c:0:69e0/128`
- `2a03:2880:f38c:80:face:b00c:0:3/128`
- `2a03:2880:f38f:120:face:b00c:0:167/128`
- `57.144.159.32/32`
- … ещё 16; полный список в `dist/report.json`.

### WhatsApp:cdn-hosts

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### custom-domains.txt

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### custom-ip-cidrs.txt

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### itdog

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### telegram:official-cidr

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:anthropic

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:autodesk

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:canva

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:category-ai-!cn

**➕ Добавлено: 12**

- `domain:aicode.googleapis.com`
- `domain:aida.googleapis.com`
- `domain:aisandbox-pa.googleapis.com`
- `domain:alkalimakersuiteapplets.pa.clients.google.com`
- `domain:alkalimakersuiteapplets.pa.clients6.google.com`
- `domain:geller-pa.googleapis.com`
- `domain:generativelanguage.googleapis.com`
- `domain:labstailwind.pa.googleapis.com`
- `domain:proactivebackend-pa.googleapis.com`
- `domain:robinfrontend-pa.googleapis.com`
- `domain_suffix:ai.dev`
- `domain_suffix:ai.google.dev`

**➖ Удалено: 9**

- `domain:ai.google.dev`
- `domain_suffix:aicode.googleapis.com`
- `domain_suffix:aida.googleapis.com`
- `domain_suffix:aisandbox-pa.googleapis.com`
- `domain_suffix:geller-pa.googleapis.com`
- `domain_suffix:generativelanguage.googleapis.com`
- `domain_suffix:labstailwind.pa.googleapis.com`
- `domain_suffix:proactivebackend-pa.googleapis.com`
- `domain_suffix:robinfrontend-pa.googleapis.com`

### v2fly:category-ai-chat-!cn

**➕ Добавлено: 12**

- `domain:aicode.googleapis.com`
- `domain:aida.googleapis.com`
- `domain:aisandbox-pa.googleapis.com`
- `domain:alkalimakersuiteapplets.pa.clients.google.com`
- `domain:alkalimakersuiteapplets.pa.clients6.google.com`
- `domain:geller-pa.googleapis.com`
- `domain:generativelanguage.googleapis.com`
- `domain:labstailwind.pa.googleapis.com`
- `domain:proactivebackend-pa.googleapis.com`
- `domain:robinfrontend-pa.googleapis.com`
- `domain_suffix:ai.dev`
- `domain_suffix:ai.google.dev`

**➖ Удалено: 9**

- `domain:ai.google.dev`
- `domain_suffix:aicode.googleapis.com`
- `domain_suffix:aida.googleapis.com`
- `domain_suffix:aisandbox-pa.googleapis.com`
- `domain_suffix:geller-pa.googleapis.com`
- `domain_suffix:generativelanguage.googleapis.com`
- `domain_suffix:labstailwind.pa.googleapis.com`
- `domain_suffix:proactivebackend-pa.googleapis.com`
- `domain_suffix:robinfrontend-pa.googleapis.com`

### v2fly:category-ai-cn

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:category-ai-ru

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:deepseek

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:discord

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:doubao

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:facebook

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:google

**➕ Добавлено: 12**

- `domain:aicode.googleapis.com`
- `domain:aida.googleapis.com`
- `domain:aisandbox-pa.googleapis.com`
- `domain:alkalimakersuiteapplets.pa.clients.google.com`
- `domain:alkalimakersuiteapplets.pa.clients6.google.com`
- `domain:geller-pa.googleapis.com`
- `domain:generativelanguage.googleapis.com`
- `domain:labstailwind.pa.googleapis.com`
- `domain:proactivebackend-pa.googleapis.com`
- `domain:robinfrontend-pa.googleapis.com`
- `domain_suffix:ai.dev`
- `domain_suffix:ai.google.dev`

**➖ Удалено: 9**

- `domain:ai.google.dev`
- `domain_suffix:aicode.googleapis.com`
- `domain_suffix:aida.googleapis.com`
- `domain_suffix:aisandbox-pa.googleapis.com`
- `domain_suffix:geller-pa.googleapis.com`
- `domain_suffix:generativelanguage.googleapis.com`
- `domain_suffix:labstailwind.pa.googleapis.com`
- `domain_suffix:proactivebackend-pa.googleapis.com`
- `domain_suffix:robinfrontend-pa.googleapis.com`

### v2fly:google-deepmind

**➕ Добавлено: 12**

- `domain:aicode.googleapis.com`
- `domain:aida.googleapis.com`
- `domain:aisandbox-pa.googleapis.com`
- `domain:alkalimakersuiteapplets.pa.clients.google.com`
- `domain:alkalimakersuiteapplets.pa.clients6.google.com`
- `domain:geller-pa.googleapis.com`
- `domain:generativelanguage.googleapis.com`
- `domain:labstailwind.pa.googleapis.com`
- `domain:proactivebackend-pa.googleapis.com`
- `domain:robinfrontend-pa.googleapis.com`
- `domain_suffix:ai.dev`
- `domain_suffix:ai.google.dev`

**➖ Удалено: 9**

- `domain:ai.google.dev`
- `domain_suffix:aicode.googleapis.com`
- `domain_suffix:aida.googleapis.com`
- `domain_suffix:aisandbox-pa.googleapis.com`
- `domain_suffix:geller-pa.googleapis.com`
- `domain_suffix:generativelanguage.googleapis.com`
- `domain_suffix:labstailwind.pa.googleapis.com`
- `domain_suffix:proactivebackend-pa.googleapis.com`
- `domain_suffix:robinfrontend-pa.googleapis.com`

### v2fly:google-gemini

**➕ Добавлено: 12**

- `domain:aicode.googleapis.com`
- `domain:aida.googleapis.com`
- `domain:aisandbox-pa.googleapis.com`
- `domain:alkalimakersuiteapplets.pa.clients.google.com`
- `domain:alkalimakersuiteapplets.pa.clients6.google.com`
- `domain:geller-pa.googleapis.com`
- `domain:generativelanguage.googleapis.com`
- `domain:labstailwind.pa.googleapis.com`
- `domain:proactivebackend-pa.googleapis.com`
- `domain:robinfrontend-pa.googleapis.com`
- `domain_suffix:ai.dev`
- `domain_suffix:ai.google.dev`

**➖ Удалено: 9**

- `domain:ai.google.dev`
- `domain_suffix:aicode.googleapis.com`
- `domain_suffix:aida.googleapis.com`
- `domain_suffix:aisandbox-pa.googleapis.com`
- `domain_suffix:geller-pa.googleapis.com`
- `domain_suffix:generativelanguage.googleapis.com`
- `domain_suffix:labstailwind.pa.googleapis.com`
- `domain_suffix:proactivebackend-pa.googleapis.com`
- `domain_suffix:robinfrontend-pa.googleapis.com`

### v2fly:google-play

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:googlefcm

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:hdrezka

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:instagram

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:jetbrains

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:kinopub

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:mega

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:meta

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:microsoft

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:microsoft-dev

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:netflix

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:nexusmods

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:notion

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:nvidia

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:openai

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:patreon

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:perplexity

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:playstation

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:protonmail

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:rutracker

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:signal

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:sony

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:soundcloud

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:spotify

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:telegram

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:threads

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:tiktok

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:tmdb

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:twitter

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:ubisoft

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:unity

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:wbgames

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:whatsapp

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:youtube

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

</details>


## Discord: правила с протоколами и портами

| Network | Destination ports | IPv4 CIDRs | IPv6 CIDRs |
|---|---|---:|---:|
| udp | 50000:65535 | 8 | 1 |
| udp | 19000:20000 | 1 | 0 |
| udp | 50000:50099, 19200:19400 | 13 | 0 |
| tcp, udp | 443 | 10 | 0 |

Each rule requires BOTH its transport and destination-port conditions; these entries are not promoted to the unrestricted IP rule.
Counts above for ordinary IPv4/IPv6 prefixes exclude all scoped rules.
