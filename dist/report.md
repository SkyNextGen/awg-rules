# 📊 Отчёт сборки правил AWG

## 🧭 Общая информация

> 🕒 **Сборка:** 30.12.2026, 04:23 МСК  
> 📦 **Репозиторий:** SkyNextGen/awg-rules  
> 📄 **Файлы:** `dist/routing.json`, `dist/routing.srs` и `dist/routing.txt`  
> 🗓 **Расписание:** ежедневно, 04:30 МСК; также вручную и после изменения кода/настроек  
> 🔄 **Сравнение со сборкой:** 29.12.2026, 06:02 МСК

---

## 🧮 Итог сборки

| Показатель | Всего | Добавлено / удалено |
|---|---:|---|
| Доменные правила | 4519 | +12 / -0 |
| IPv4-префиксы | 1145 | +0 / -0 |
| IPv6-префиксы | 791 | +0 / -0 |

Другие доменные условия (keyword/regexp): **9**. Они также учитываются в списке изменений.

**Обрезка SRS:** НЕТ. Проверены допустимые размеры, сети и обратное преобразование JSON → SRS → JSON.

Изменения показывают записи правил: укрупнение CIDR или замена поддоменов одним suffix может изменить счётчики без потери покрытия.

## 🚦 Статус

### ✅ Сборка завершена

### 📄 NDMS / routing.txt

Домены: **4517**, IPv4: **1145**, IPv6: **791**.
Точные домены становятся суффиксами: **90** исходных правил. Исключены правила с протоколами/портами: **4**; keyword/regexp: **9**. Оба формата собраны из одного снимка источников.

### 💬 WhatsApp / свежий DNS CDN

Проверено имён: **2269**; с публичными адресами: **1460**. Наблюдалось IP: **1882** (IPv4: 1178, IPv6: 704).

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
| Meta:ITDog-IPv6 | 45 | +0 / -0 |
| Meta:Loyalsoldier | 125 | +0 / -0 |
| Meta:MetaCubeX | 125 | +0 / -0 |
| Meta:geofeed | 353 | +0 / -0 |
| Meta:geofeed-corp | 153 | +0 / -0 |
| WhatsApp:cdn-dns | 1879 | +30 / -32 |
| WhatsApp:cdn-hosts | 2269 | +0 / -0 |
| custom-domains.txt | 91 | +0 / -0 |
| custom-ip-cidrs.txt | 23 | +0 / -0 |
| itdog | 1181 | +0 / -0 |
| telegram:official-cidr | 11 | +0 / -0 |
| v2fly:anthropic | 21 | +0 / -0 |
| v2fly:autodesk | 558 | +0 / -0 |
| v2fly:canva | 6 | +0 / -0 |
| v2fly:category-ai-!cn | 257 | +1 / -0 |
| v2fly:category-ai-chat-!cn | 257 | +1 / -0 |
| v2fly:category-ai-cn | 147 | +7 / -0 |
| v2fly:category-ai-ru | 14 | +0 / -0 |
| v2fly:deepseek | 2 | +0 / -0 |
| v2fly:discord | 28 | +0 / -0 |
| v2fly:doubao | 34 | +1 / -0 |
| v2fly:facebook | 397 | +0 / -0 |
| v2fly:google | 1157 | +1 / -0 |
| v2fly:google-deepmind | 64 | +1 / -0 |
| v2fly:google-gemini | 64 | +1 / -0 |
| v2fly:google-play | 10 | +0 / -0 |
| v2fly:googlefcm | 12 | +0 / -0 |
| v2fly:hdrezka | 16 | +0 / -0 |
| v2fly:instagram | 74 | +0 / -0 |
| v2fly:jetbrains | 25 | +0 / -0 |
| v2fly:kinopub | 19 | +0 / -0 |
| v2fly:mega | 7 | +0 / -0 |
| v2fly:meta | 559 | +0 / -0 |
| v2fly:microsoft | 747 | +5 / -23 |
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
| v2fly:telegram | 22 | +0 / -0 |
| v2fly:threads | 2 | +0 / -0 |
| v2fly:tiktok | 44 | +4 / -0 |
| v2fly:tmdb | 4 | +0 / -0 |
| v2fly:twitter | 26 | +1 / -0 |
| v2fly:ubisoft | 31 | +0 / -0 |
| v2fly:unity | 11 | +0 / -0 |
| v2fly:wbgames | 6 | +0 / -0 |
| v2fly:whatsapp | 11 | +0 / -0 |
| v2fly:youtube | 194 | +0 / -0 |

Записи разных источников могут пересекаться, поэтому сумма строк этой таблицы не равна итоговому числу правил. Для нового формата источников первый запуск сохраняет базу сравнения.

## 📈 Тренд за последние успешные запуски

Использовано запусков: **7 из 7**. Сравнение выполняется с предыдущей успешной сборкой, включая ручные запуски.

| Показатель | Среднее | Δ к прошлой |
|---|---:|---:|
| Домены | 4498.6 | +11 |
| IPv4 | 1145.0 | +0 |
| IPv6 | 791.0 | +0 |

| Сборка (МСК) | Домены | IPv4 | IPv6 |
|---|---:|---:|---:|
| 23.12.2026, 03:34 МСК | 4492 | 1145 | 791 |
| 24.12.2026, 03:29 МСК | 4492 | 1145 | 791 |
| 25.12.2026, 03:21 МСК | 4493 | 1145 | 791 |
| 26.12.2026, 03:12 МСК | 4493 | 1145 | 791 |
| 27.12.2026, 02:45 МСК | 4493 | 1145 | 791 |
| 29.12.2026, 06:02 МСК | 4508 | 1145 | 791 |
| 30.12.2026, 04:23 МСК | 4519 | 1145 | 791 |

## 🌐 BGP и fallback

| ASN | Источник | Префиксов до общего объединения | Получено (МСК) |
|---|---|---:|---|
| AS11807 | RIPEstat | 4 | 30.12.2026, 04:23 МСК |
| AS32934 | RIPEstat | 36 | 30.12.2026, 04:23 МСК |
| AS44907 | RIPEstat | 2 | 30.12.2026, 04:23 МСК |
| AS54115 | RIPEstat | 3 | 30.12.2026, 04:23 МСК |
| AS59930 | RIPEstat | 3 | 30.12.2026, 04:23 МСК |
| AS62014 | RIPEstat | 4 | 30.12.2026, 04:23 МСК |
| AS62041 | RIPEstat | 6 | 30.12.2026, 04:23 МСК |
| AS63293 | RIPEstat | 86 | 30.12.2026, 04:23 МСК |
| AS211157 | RIPEstat | 3 | 30.12.2026, 04:23 МСК |

## 🔐 SHA256

- `routing.json`: `d50ae1eaf979d052e9cd029fdba6e92dde51aade67b63b7ad53d1a55c8dfc68c`
- `routing.srs`: `3f9c59bf6fe4d89f94266070fabd35f15c8f69eb25aef02f846e17e932e19158`
- `routing.txt`: `0953d8f34eede37be3144865f957fa2b1fbecf23c63c59d0f1beaab6c8165d83`

<details>
<summary>🔄 Изменения — первые 20 записей в каждой группе</summary>

### domains

**➕ Добавлено: 12**

- `domain_regex:^productionresultssa\d+\.blob\.core\.windows\.net$`
- `domain_suffix:azurecr.io`
- `domain_suffix:chat.baidu.com`
- `domain_suffix:doubao.link`
- `domain_suffix:google.ai`
- `domain_suffix:int-azure-api.net`
- `domain_suffix:minimax.cn`
- `domain_suffix:modelscope.cn`
- `domain_suffix:qianwenaiapi.com`
- `domain_suffix:siliconflow.cn`
- `domain_suffix:windows-ppe.net`
- `domain_suffix:yiyan.baidu.com`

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

**➕ Добавлено: 30**

- `2a03:2880:f337:120:face:b00c:0:167/128`
- `2a03:2880:f354:120:face:b00c:0:167/128`
- `2a03:2880:f36c:120:face:b00c:0:167/128`
- `2a03:2880:f36c:121:face:b00c:0:7260/128`
- `2a03:2880:f36c:195:face:b00c:0:4619/128`
- `2a03:2880:f36c:196:face:b00c:0:69e0/128`
- `2a03:2880:f36c:1:face:b00c:0:25de/128`
- `2a03:2880:f36c:80:face:b00c:0:3/128`
- `2a03:2880:f36c:8d:face:b00c:0:2/128`
- `2a03:2880:f386:120:face:b00c:0:167/128`
- `2a03:2880:f38c:121:face:b00c:0:7260/128`
- `2a03:2880:f38c:196:face:b00c:0:69e0/128`
- `2a03:2880:f38c:80:face:b00c:0:3/128`
- `57.144.1.32/32`
- `57.144.215.32/32`
- `57.144.216.1/32`
- `57.144.216.128/32`
- `57.144.216.141/32`
- `57.144.217.149/32`
- `57.144.217.150/32`
- … ещё 10; полный список в `dist/report.json`.

**➖ Удалено: 32**

- `2a03:2880:f31a:120:face:b00c:0:167/128`
- `2a03:2880:f31d:121:face:b00c:0:7260/128`
- `2a03:2880:f31d:195:face:b00c:0:4619/128`
- `2a03:2880:f31d:196:face:b00c:0:69e0/128`
- `2a03:2880:f31d:1:face:b00c:0:25de/128`
- `2a03:2880:f31d:80:face:b00c:0:3/128`
- `2a03:2880:f31d:8d:face:b00c:0:2/128`
- `2a03:2880:f35a:120:face:b00c:0:167/128`
- `2a03:2880:f35a:121:face:b00c:0:7260/128`
- `2a03:2880:f35a:196:face:b00c:0:69e0/128`
- `2a03:2880:f35a:80:face:b00c:0:3/128`
- `2a03:2880:f381:120:face:b00c:0:167/128`
- `2a03:2880:f389:120:face:b00c:0:167/128`
- `2a03:2880:f38f:120:face:b00c:0:167/128`
- `57.144.103.32/32`
- `57.144.117.32/32`
- `57.144.17.32/32`
- `57.144.180.128/32`
- `57.144.181.150/32`
- `57.144.181.32/31`
- … ещё 12; полный список в `dist/report.json`.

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

**➕ Добавлено: 1**

- `domain_suffix:google.ai`

**➖ Удалено: 0**

- —

### v2fly:category-ai-chat-!cn

**➕ Добавлено: 1**

- `domain_suffix:google.ai`

**➖ Удалено: 0**

- —

### v2fly:category-ai-cn

**➕ Добавлено: 7**

- `domain_suffix:chat.baidu.com`
- `domain_suffix:doubao.link`
- `domain_suffix:minimax.cn`
- `domain_suffix:modelscope.cn`
- `domain_suffix:qianwenaiapi.com`
- `domain_suffix:siliconflow.cn`
- `domain_suffix:yiyan.baidu.com`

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

**➕ Добавлено: 1**

- `domain_suffix:doubao.link`

**➖ Удалено: 0**

- —

### v2fly:facebook

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:google

**➕ Добавлено: 1**

- `domain_suffix:google.ai`

**➖ Удалено: 0**

- —

### v2fly:google-deepmind

**➕ Добавлено: 1**

- `domain_suffix:google.ai`

**➖ Удалено: 0**

- —

### v2fly:google-gemini

**➕ Добавлено: 1**

- `domain_suffix:google.ai`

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

**➕ Добавлено: 5**

- `domain_regex:^productionresultssa\d+\.blob\.core\.windows\.net$`
- `domain_suffix:applicationinsights.azure.com`
- `domain_suffix:azurecr.io`
- `domain_suffix:int-azure-api.net`
- `domain_suffix:windows-ppe.net`

**➖ Удалено: 23**

- `domain:dc.applicationinsights.azure.com`
- `domain:live.applicationinsights.azure.com`
- `domain:productionresultssa0.blob.core.windows.net`
- `domain:productionresultssa1.blob.core.windows.net`
- `domain:productionresultssa10.blob.core.windows.net`
- `domain:productionresultssa11.blob.core.windows.net`
- `domain:productionresultssa12.blob.core.windows.net`
- `domain:productionresultssa13.blob.core.windows.net`
- `domain:productionresultssa14.blob.core.windows.net`
- `domain:productionresultssa15.blob.core.windows.net`
- `domain:productionresultssa16.blob.core.windows.net`
- `domain:productionresultssa17.blob.core.windows.net`
- `domain:productionresultssa18.blob.core.windows.net`
- `domain:productionresultssa19.blob.core.windows.net`
- `domain:productionresultssa2.blob.core.windows.net`
- `domain:productionresultssa3.blob.core.windows.net`
- `domain:productionresultssa4.blob.core.windows.net`
- `domain:productionresultssa5.blob.core.windows.net`
- `domain:productionresultssa6.blob.core.windows.net`
- `domain:productionresultssa7.blob.core.windows.net`
- … ещё 3; полный список в `dist/report.json`.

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

**➕ Добавлено: 4**

- `domain_suffix:ads-api.tiktok.com`
- `domain_suffix:ads-sg.tiktok.com`
- `domain_suffix:ads.tiktok.com`
- `domain_suffix:analytics-sg.tiktok.com`

**➖ Удалено: 0**

- —

### v2fly:tmdb

**➕ Добавлено: 0**

- —

**➖ Удалено: 0**

- —

### v2fly:twitter

**➕ Добавлено: 1**

- `domain:ads-api.twitter.com`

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
