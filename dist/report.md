# 📊 Отчёт сборки правил AWG

## 🧭 Общая информация

> 🕒 **Сборка:** 12.12.2026, 13:36 МСК  
> 📦 **Репозиторий:** SkyNextGen/awg-rules  
> 📄 **Файлы:** `dist/routing.json`, `dist/routing.srs` и `dist/routing.txt`  
> 🗓 **Расписание:** ежедневно, 04:30 МСК; также вручную и после изменения кода/настроек  
> 🔄 **Сравнение со сборкой:** 11.12.2026, 13:23 МСК

---

## 🧮 Итог сборки

| Показатель | Всего | Добавлено / удалено |
|---|---:|---|
| Доменные правила | 4466 | +1 / -0 |
| IPv4-префиксы | 1147 | +0 / -0 |
| IPv6-префиксы | 793 | +0 / -0 |

Другие доменные условия (keyword/regexp): **8**. Они также учитываются в списке изменений.

**Обрезка SRS:** НЕТ. Проверены допустимые размеры, сети и обратное преобразование JSON → SRS → JSON.

Изменения показывают записи правил: укрупнение CIDR или замена поддоменов одним suffix может изменить счётчики без потери покрытия.

## 🚦 Статус

### ✅ Сборка завершена

### 📄 NDMS / routing.txt

Домены: **4464**, IPv4: **1147**, IPv6: **793**.
Точные домены становятся суффиксами: **90** исходных правил. Исключены правила с протоколами/портами: **4**; keyword/regexp: **8**. Оба формата собраны из одного снимка источников.

### 💬 WhatsApp / свежий DNS CDN

Проверено имён: **2269**; с публичными адресами: **1465**. Наблюдалось IP: **1895** (IPv4: 1185, IPv6: 710).

Пропущено запросов: **0**; ответов резервного Cloudflare: **0**. 

Google Public DNS и резервный Cloudflare через DoH используются только при сборке. DNS роутера не меняется. Точные адреса узлов вне ASN Meta входят в общие IP-правила SRS и TXT. TTL и ответы сохранены в `whatsapp-dns.json`; старые DNS-адреса при ошибке не подмешиваются.

### 🟢 Предупреждений нет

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
| Meta:ITDog-IPv6 | 44 | +0 / -0 |
| Meta:Loyalsoldier | 123 | +0 / -0 |
| Meta:MetaCubeX | 123 | +0 / -0 |
| Meta:geofeed | 363 | +0 / -0 |
| Meta:geofeed-corp | 153 | +0 / -0 |
| WhatsApp:cdn-dns | 1892 | +39 / -34 |
| WhatsApp:cdn-hosts | 2269 | +0 / -0 |
| custom-domains.txt | 90 | +0 / -0 |
| custom-ip-cidrs.txt | 23 | +0 / -0 |
| itdog | 1181 | +0 / -0 |
| telegram:official-cidr | 11 | +0 / -0 |
| v2fly:anthropic | 21 | +0 / -0 |
| v2fly:autodesk | 558 | +0 / -0 |
| v2fly:canva | 6 | +0 / -0 |
| v2fly:category-ai-!cn | 238 | +8 / -0 |
| v2fly:category-ai-chat-!cn | 238 | +8 / -0 |
| v2fly:category-ai-cn | 131 | +0 / -0 |
| v2fly:category-ai-ru | 13 | +0 / -0 |
| v2fly:deepseek | 2 | +0 / -0 |
| v2fly:discord | 28 | +0 / -0 |
| v2fly:doubao | 33 | +0 / -0 |
| v2fly:facebook | 397 | +0 / -0 |
| v2fly:google | 1133 | +7 / -0 |
| v2fly:google-deepmind | 57 | +7 / -0 |
| v2fly:google-gemini | 57 | +7 / -0 |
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
| v2fly:openai | 29 | +0 / -0 |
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
| v2fly:youtube | 178 | +0 / -0 |

Записи разных источников могут пересекаться, поэтому сумма строк этой таблицы не равна итоговому числу правил. Для нового формата источников первый запуск сохраняет базу сравнения.

## 📈 Тренд за последние успешные запуски

Использовано запусков: **7 из 7**. Сравнение выполняется с предыдущей успешной сборкой, включая ручные запуски.

| Показатель | Среднее | Δ к прошлой |
|---|---:|---:|
| Домены | 4465.1 | +1 |
| IPv4 | 1146.0 | +0 |
| IPv6 | 792.4 | +0 |

| Сборка (МСК) | Домены | IPv4 | IPv6 |
|---|---:|---:|---:|
| 06.12.2026, 16:02 МСК | 4465 | 1145 | 791 |
| 07.12.2026, 04:55 МСК | 4465 | 1145 | 791 |
| 08.12.2026, 09:47 МСК | 4465 | 1146 | 793 |
| 09.12.2026, 07:53 МСК | 4465 | 1146 | 793 |
| 10.12.2026, 11:54 МСК | 4465 | 1146 | 793 |
| 11.12.2026, 13:23 МСК | 4465 | 1147 | 793 |
| 12.12.2026, 13:36 МСК | 4466 | 1147 | 793 |

## 🌐 BGP и fallback

| ASN | Источник | Префиксов до общего объединения | Получено (МСК) |
|---|---|---:|---|
| AS11807 | RIPEstat | 4 | 12.12.2026, 13:36 МСК |
| AS32934 | RIPEstat | 36 | 12.12.2026, 13:36 МСК |
| AS44907 | RIPEstat | 2 | 12.12.2026, 13:36 МСК |
| AS54115 | RIPEstat | 3 | 12.12.2026, 13:36 МСК |
| AS59930 | RIPEstat | 3 | 12.12.2026, 13:36 МСК |
| AS62014 | RIPEstat | 4 | 12.12.2026, 13:36 МСК |
| AS62041 | RIPEstat | 6 | 12.12.2026, 13:36 МСК |
| AS63293 | RIPEstat | 86 | 12.12.2026, 13:36 МСК |
| AS211157 | RIPEstat | 3 | 12.12.2026, 13:36 МСК |

## 🔐 SHA256

- `routing.json`: `8cf032eb0ab18e6687d3e79c71a7fe4d46778db4f30a6ab16165d70de3b14c93`
- `routing.srs`: `f326f961e0224807ae17467fd5887fe2314f07b1f0522c3b93aa4d2c8cfc8599`
- `routing.txt`: `db480a8a7f574c57d29b83c4334ad54155eba00ee46ee6e4d9f15a55420842cd`

<details>
<summary>🔄 Изменения — первые 20 записей в каждой группе</summary>

### domains

**➕ Добавлено: 1**

- `domain_suffix:qwen.com`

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

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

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

**➕ Добавлено: 39**

- `157.240.169.164/32`
- `2a03:2880:f23b:c7:face:b00c:0:167/128`
- `2a03:2880:f31a:120:face:b00c:0:167/128`
- `2a03:2880:f321:120:face:b00c:0:167/128`
- `2a03:2880:f322:120:face:b00c:0:167/128`
- `2a03:2880:f333:120:face:b00c:0:167/128`
- `2a03:2880:f35a:120:face:b00c:0:167/128`
- `2a03:2880:f35a:121:face:b00c:0:7260/128`
- `2a03:2880:f35a:195:face:b00c:0:4619/128`
- `2a03:2880:f35a:196:face:b00c:0:69e0/128`
- `2a03:2880:f35a:1:face:b00c:0:25de/128`
- `2a03:2880:f35a:80:face:b00c:0:3/128`
- `2a03:2880:f35a:8d:face:b00c:0:2/128`
- `2a03:2880:f366:120:face:b00c:0:167/128`
- `2a03:2880:f366:121:face:b00c:0:7260/128`
- `2a03:2880:f366:196:face:b00c:0:69e0/128`
- `2a03:2880:f366:80:face:b00c:0:3/128`
- `2a03:2880:f367:120:face:b00c:0:167/128`
- `2a03:2880:f36b:120:face:b00c:0:167/128`
- `2a03:2880:f374:120:face:b00c:0:167/128`
- … ещё 19; полный список в `dist/report.json`.

**➖ Удалено: 34**

- `157.240.169.161/32`
- `157.240.17.60/32`
- `157.240.241.1/32`
- `157.240.241.200/32`
- `157.240.241.60/31`
- `2a03:2880:f012:10c:face:b00c:0:3/128`
- `2a03:2880:f012:1d2:face:b00c:0:69e0/128`
- `2a03:2880:f212:1c4:face:b00c:0:7260/128`
- `2a03:2880:f212:1d1:face:b00c:0:167/128`
- `2a03:2880:f32a:120:face:b00c:0:167/128`
- `2a03:2880:f337:120:face:b00c:0:167/128`
- `2a03:2880:f347:120:face:b00c:0:167/128`
- `2a03:2880:f34d:120:face:b00c:0:167/128`
- `2a03:2880:f37a:120:face:b00c:0:167/128`
- `2a03:2880:f381:120:face:b00c:0:167/128`
- `2a03:2880:f381:121:face:b00c:0:7260/128`
- `2a03:2880:f381:195:face:b00c:0:4619/128`
- `2a03:2880:f381:196:face:b00c:0:69e0/128`
- `2a03:2880:f381:1:face:b00c:0:25de/128`
- `2a03:2880:f381:80:face:b00c:0:3/128`
- … ещё 14; полный список в `dist/report.json`.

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

**➕ Добавлено: 8**

- `domain:aicode.clients.google.com`
- `domain:aicode.clients6.google.com`
- `domain:alkalicore-pa.clients.google.com`
- `domain:alkalimakersuite-pa.clients.google.com`
- `domain:antigravity.static.usercontent.goog`
- `domain:webchannel-alkalimakersuite-pa.clients.google.com`
- `domain_suffix:antigravity.google.com`
- `domain_suffix:qwen.com`

**➖ Удалено: 0**

- —

### v2fly:category-ai-chat-!cn

**➕ Добавлено: 8**

- `domain:aicode.clients.google.com`
- `domain:aicode.clients6.google.com`
- `domain:alkalicore-pa.clients.google.com`
- `domain:alkalimakersuite-pa.clients.google.com`
- `domain:antigravity.static.usercontent.goog`
- `domain:webchannel-alkalimakersuite-pa.clients.google.com`
- `domain_suffix:antigravity.google.com`
- `domain_suffix:qwen.com`

**➖ Удалено: 0**

- —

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

**➕ Добавлено: 7**

- `domain:aicode.clients.google.com`
- `domain:aicode.clients6.google.com`
- `domain:alkalicore-pa.clients.google.com`
- `domain:alkalimakersuite-pa.clients.google.com`
- `domain:antigravity.static.usercontent.goog`
- `domain:webchannel-alkalimakersuite-pa.clients.google.com`
- `domain_suffix:antigravity.google.com`

**➖ Удалено: 0**

- —

### v2fly:google-deepmind

**➕ Добавлено: 7**

- `domain:aicode.clients.google.com`
- `domain:aicode.clients6.google.com`
- `domain:alkalicore-pa.clients.google.com`
- `domain:alkalimakersuite-pa.clients.google.com`
- `domain:antigravity.static.usercontent.goog`
- `domain:webchannel-alkalimakersuite-pa.clients.google.com`
- `domain_suffix:antigravity.google.com`

**➖ Удалено: 0**

- —

### v2fly:google-gemini

**➕ Добавлено: 7**

- `domain:aicode.clients.google.com`
- `domain:aicode.clients6.google.com`
- `domain:alkalicore-pa.clients.google.com`
- `domain:alkalimakersuite-pa.clients.google.com`
- `domain:antigravity.static.usercontent.goog`
- `domain:webchannel-alkalimakersuite-pa.clients.google.com`
- `domain_suffix:antigravity.google.com`

**➖ Удалено: 0**

- —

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
