# custom_geoip — русский whitelist и облегчённые GeoIP/Geosite датасеты для Xray

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Auto-update](https://img.shields.io/badge/update-weekly-brightgreen)](https://github.com/d010b/custom_geoip)

Специализированный репозиторий с облегчёнными датасетами **GeoIP** и **Geosite**, а также с **белыми списками сетей (whitelist) для сотовых операторов РФ**, собранными в файле `whitelist_url.txt`. Проект предназначен для пользователей, которым важна точность и минимальный размер датасетов, а также для блокировки вредоносного трафика и автоматического сканирования серверов.

**Ключевые слова:** whitelist РФ, белый список сотовых операторов, GeoIP Xray, Geosite Xray, custom_geoip.dat, whitelist_url.txt, блокировка сканеров, firehol, облегчённые датасеты, Xray-core, маршрутизация.

---

## Содержание

- [Что такое whitelist_url.txt и зачем он нужен](#что-такое-whitelist_urltxt-и-зачем-он-нужен)
- [Категории датасетов](#категории-датасетов)
- [Установка и использование](#установка-и-использование)
- [Пример конфигурации маршрутизации](#пример-конфигурации-маршрутизации)
- [Прямые ссылки для скачивания](#прямые-ссылки-для-скачивания)
- [Частота обновления](#частота-обновления)
- [Лицензия](#лицензия)

---

## Что такое whitelist_url.txt и зачем он нужен

Файл `whitelist_url.txt` содержит **белые списки IP-адресов и диапазонов, используемых сотовыми операторами**. Эти списки позволяют:

- **Направлять трафик к российским ресурсам напрямую (direct)**, минуя проксирование — это снижает нагрузку на прокси-сервер и ускоряет доступ к локальным сервисам.
- **Исключать из проксирования трафик, который и так доступен в РФ**, что особенно важно для пользователей мобильных операторов.
- **Использовать категорию `whitelist` в GeoIP-датасете** для построения правил маршрутизации.

Категория `whitelist` входит в состав `filtered/geoip.dat` и `custom_geoip.dat`. В файле `whitelist_url.txt` собраны актуальные диапазоны, которые автоматически обновляются.

> **Важно:** файл `whitelist_url.txt` — это исходный список URL/IP-диапазонов, на основе которого формируется категория `whitelist` в GeoIP-датасете. Для использования достаточно категории `geoip:whitelist`.

### Отличие от других источников

В отличие от большинства сторонних whitelist-списков, данный проект обеспечивает **максимальное соответствие реальным диапазонам сотовых операторов РФ** и не содержит фейковых диапазонов, сгенерированных при помощи ИИ или фантазии автора. Списки формируются на основе фактических данных и регулярно верифицируются, что минимизирует попадание в датасет несуществующих или неактуальных IP-диапазонов.

---

## Категории датасетов

### GeoIP (`filtered/geoip.dat`)

| Категория | Назначение |
|---|---|
| `whitelist` | **Белые списки сотовых операторов РФ** (на основе `whitelist_url.txt`) |
| `firehol` | Агрегированный список атакующих IP (блокировка сканеров) |
| `max` | Дополнительная категория для прямого маршрута |
| `avito`, `wb`, `ozon`, `sber` | Платформенные теги для российских сервисов |
| `geo-detect` | Определение геолокации |
| `ru`, `ru-blocked`, `ru-blocked-community` | Российские и заблокированные в РФ ресурсы |
| `cloudflare`, `cloudfront`, `ddos-guard`, `google`, `facebook`, `netflix`, `telegram`, `twitter`, `yandex`, `tor`, `private`, `re-filter`, `ruhack` | Прочие категории |

### Geosite (`filtered/geosite.dat`)

Доступные категории включают: `category-ru`, `tiktok`, `category-media-ru`, `vk`, `meta`, `yandex`, `zoom`, `win-spy`, `category-ai-chat-!cn`, `tld-ru`, `youtube`, `ru-available-only-inside`, `steam`, `whatsapp`, `category-ads-all`, `private`, `roblox`, `ru-blocked-all`, `wildberries`, `ozon`, `avito`, `category-bank-ru`, `category-gov-ru`, `category-anticensorship`, `telegram`, `instagram`, `category-ecommerce-ru`, `category-ip-geo-detect` и другие.

---

## Установка и использование

1. Скачайте `filtered/geoip.dat` и `filtered/geosite.dat` (или `custom_geoip.dat`) в директорию assets вашего софта.
2. Добавьте правила маршрутизации в конфигурацию.
3. Для автоматических обновлений используйте прямые ссылки (см. ниже).

Прямые ссылки для скачивания
GeoIP (filtered): https://raw.githubusercontent.com/d010b/custom_geoip/main/filtered/geoip.dat

Geosite (filtered): https://raw.githubusercontent.com/d010b/custom_geoip/main/filtered/geosite.dat

custom_geoip.dat: https://raw.githubusercontent.com/d010b/custom_geoip/main/custom_geoip.dat

Исходный whitelist: https://raw.githubusercontent.com/d010b/custom_geoip/main/whitelist_url.txt


geosite:

url: 
	https://raw.githubusercontent.com/d010b/custom_geoip/main/filtered/geosite.dat
```json
  keep_categories:
    - "category-ru"
    - "tiktok"
    - "category-media-ru"
    - "vk"
    - "meta"
    - "category-game-platforms-download"
    - "yandex"
    - "zoom"
    - "win-spy"
    - "category-ai-chat-!cn"
    - "tld-ru"
    - "youtube"
    - "ru-available-only-inside"
    - "steam"
    - "whatsapp"
    - "category-ads-all"
    - "private"
    - "roblox"
    - "ru-blocked-all"
    - "wildberries"
    - "category-ads"
    - "category-porn"
    - "category-games"
    - "ozon"
    - "win-extra"
    - "antifilter-download-community"
    - "avito"
    - "category-retail-ru"
    - "microsoft"
    - "category-speedtest"
    - "category-bank-ru"
    - "category-gov-ru"
    - "category-anticensorship"
    - "noip"
    - "pinterest"
    - "amazon"
    - "mailru-group"
    - "category-entertainment-ru"
    - "cloudflare"
    - "hdrezka"
    - "google"
    - "ru-blocked"
    - "telegram"
    - "instagram"
    - "category-travel-ru"
    - "category-ecommerce-ru"
    - "category-ip-geo-detect"
```
  geoip:

  url: 
  	https://raw.githubusercontent.com/d010b/custom_geoip/main/filtered/geoip.dat
  ```json
  keep_categories:
    - "cloudflare"
    - "cloudfront"
    - "firehol"
    - "ddos-guard"
    - "facebook"
    - "google"
    - "netflix"
    - "private"
    - "re-filter"
    - "ru"
    - "ru-blocked"
    - "ru-blocked-community"
    - "telegram"
    - "twitter"
    - "yandex"
    - "tor"
    - "whitelist"
    - "max"
    - "avito"
    - "wb"
    - "ozon"
    - "sber"
    - "ruhack"
    - "geo-detect"
 ```
 
License
This project is licensed under the MIT License
