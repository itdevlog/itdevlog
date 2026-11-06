# Привет 👋

Я **itdevlog** — разработчик, который делает **Telegram-ботов, Mini Apps, веб-сервисы и Android-приложения**
на Python и Kotlin и доводит их до самостоятельного хостинга на своих серверах.

Фокус: асинхронный backend, интеграции с Telegram, FastAPI, Svelte/PWA-фронтенды,
Android на Jetpack Compose и аккуратная эксплуатация (systemd, Caddy, Docker, резервные копии) через скрипты.

---

## 🧭 Направления

| Область | Что делаю |
|---|---|
| 🤖 **Telegram-боты** | Асинхронные боты на `python-telegram-bot` и `aiogram`: уведомления, FSM, планировщики, админ-панели |
| 📱 **Mini Apps** | Веб-приложения внутри Telegram (`WebApp`): FastAPI + Svelte, проверка `initData`, PWA |
| 🌐 **Веб-сервисы** | REST API и публичные сайты на FastAPI, Svelte 5 + Vite, ванильном JS, Web Push, карты MapLibre/OSM |
| 📍 **Android** | Kotlin, Jetpack Compose, foreground-сервисы, WebSocket и собственный self-hosted backend |
| 🏗 **Legacy-модернизация** | FastAPI + React поверх SQL Server 2000: роли, сессии, аудит, параллельная работа со старыми системами |
| 🛠 **Эксплуатация** | Self-hosting на Debian: `manage.sh`, systemd, Caddy/HTTPS, Docker Compose, SQLite, ntfy, бэкапы и откаты |
| ☕ **Java** | Учебные и десктопные проекты (Java 8, JavaFX, Maven) |

---

## 📦 Избранные проекты

### 🏫 raspisanie — расписание школы в Telegram
Telegram-бот и публичный PWA-сайт расписания с **автоматическими уведомлениями о заменах**.
Несколько школ, классы/учителя/кабинеты, напоминания, Mini App, Web Push и edge-развёртывание.
`Python 3.11` · `python-telegram-bot` · `FastAPI` · `Svelte 5` · `MIT`
→ [itdevlog/raspisanie](https://git.dev.devlogit.ru/itdevlog/raspisanie)

### 🫁 peakflow — дневник пикфлоуметрии для семьи
Telegram-бот и Mini App для отслеживания пиковой скорости выдоха (ПСВ): графики, аналитика,
PDF-отчёт врачу, геймификация. Мульти-семейный, с самопропускной регистрацией.
`Python 3.11` · `aiogram` · `FastAPI` · `SQLite` · `MIT`
→ [itdevlog/peakflow](https://git.dev.devlogit.ru/itdevlog/peakflow)

### 📍 Family Tracker — семейный трекер местоположения
Android-приложение с двумя ролями и собственным сервером: живая карта, история маршрута,
геозоны, SOS, тихие часы и push через self-hosted ntfy. Без Google-аккаунтов, Firebase и сторонних облаков.
`Kotlin` · `Jetpack Compose` · `Ktor` · `SQLite` · `WebSocket`
→ [itdevlog/android](https://git.dev.devlogit.ru/itdevlog/android)

### 🚌 transport — транспорт Екатеринбурга
Веб-приложение и PWA к городскому транспортному порталу: живые прогнозы, карта, маршруты,
остановки и избранное. Сервер прячет токен и обходит CORS, клиент работает без сборки.
`Python 3` · `vanilla JS` · `MapLibre` · `OpenStreetMap` · `SQLite`
→ [itdevlog/transport](https://git.dev.devlogit.ru/itdevlog/transport)

### 🖥 ServerBot — управление парком VPS из Telegram
Бот для мониторинга и администрирования Debian-серверов по SSH: метрики, сервисы,
обновления, Docker, алерты. Опасные действия — только с подтверждением и аудитом.
`Python` · `python-telegram-bot` · `SSH`
→ [itdevlog/ServerBot](https://git.dev.devlogit.ru/itdevlog/ServerBot)

### ⚙️ manage — шаблон эксплуатации Telegram-бота
Один `manage.sh` для установки, обновления, бэкапов, диагностики и HTTPS: `install`,
`update`, `doctor`, `backup/restore`, `caddy`. Много инстансов на одном сервере.
`Bash` · `systemd` · `Caddy` · `MIT`
→ [itdevlog/manage](https://git.dev.devlogit.ru/itdevlog/manage)

---

## 📚 Все публичные репозитории

### 🤖 Боты и Mini Apps

- **[raspisanie](https://git.dev.devlogit.ru/itdevlog/raspisanie)** — расписание школы: Telegram-бот, PWA и уведомления о заменах.
- **[peakflow](https://git.dev.devlogit.ru/itdevlog/peakflow)** — дневник ПСВ: бот, Mini App, графики и PDF-отчёт врачу.
- **[alice](https://git.dev.devlogit.ru/itdevlog/alice)** — навык Яндекс.Алисы с LLM через OpenAI-совместимый API, погодой и памятью диалога.
- **[ServerBot](https://git.dev.devlogit.ru/itdevlog/ServerBot)** — мониторинг и администрирование VPS из Telegram по SSH.
- **[TelegramBotGame](https://git.dev.devlogit.ru/itdevlog/TelegramBotGame)** — Telegram-бот с мини-играми и статистикой.
- **[manage](https://git.dev.devlogit.ru/itdevlog/manage)** — переиспользуемый `manage.sh` для эксплуатации ботов.

### 🌐 Веб и мобильные

- **[android](https://git.dev.devlogit.ru/itdevlog/android)** — Family Tracker: Android-клиент и self-hosted сервер на Ktor.
- **[transport](https://git.dev.devlogit.ru/itdevlog/transport)** — PWA «Маршрут»: прогнозы, карта и остановки Екатеринбурга.
- **[homepanel](https://git.dev.devlogit.ru/itdevlog/homepanel)** — домашняя панель «кто дома» по WiFi-клиентам OpenWrt, с историей и аналитикой.
- **[ads](https://git.dev.devlogit.ru/itdevlog/ads)** — веб-интерфейс диспетчерской ЖКХ поверх SQL Server 2000, на FastAPI и React.
- **[portfolio](https://git.dev.devlogit.ru/itdevlog/portfolio)** — персональный лендинг с RU/EN и тринадцатью вариантами дизайна.
- **[armada-med](https://git.dev.devlogit.ru/itdevlog/armada-med)** — концепты лендинга для медицинской клиники, четыре варианта оформления.
- **[pi](https://git.dev.devlogit.ru/itdevlog/pi)** — эксперименты: заставка OpenCode и проектные документы веб-обёртки «Маршрут».

### 🖥 Desktop и адаптации

- **[school](https://git.dev.devlogit.ru/itdevlog/school)** — JavaFX-приложение: проверка очерёдности в 1 класс по данным портала города (Java 8, Maven).
- **[lampac](https://git.dev.devlogit.ru/itdevlog/lampac)** — адаптация Lampac NextGen: self-hosted backend для Lampa с включёнными модулями.
- **[free-my-tv](https://git.dev.devlogit.ru/itdevlog/free-my-tv)** — личный форк Free My TV для Xiaomi Mi TV Stick: debloat PatchWall и настройки пульта.

---

## 🌐 English

I build **Telegram bots, Mini Apps, web services and Android apps** in Python and Kotlin — with an
emphasis on async backends, FastAPI, Svelte/PWA and Jetpack Compose frontends, and clean self-hosting
(systemd, Caddy, Docker, SQLite, backups).

**Featured:** [raspisanie](https://git.dev.devlogit.ru/itdevlog/raspisanie) — school schedule bot + PWA with
change alerts · [peakflow](https://git.dev.devlogit.ru/itdevlog/peakflow) — PEF diary (bot + Mini App) ·
[Family Tracker](https://git.dev.devlogit.ru/itdevlog/android) — self-hosted parental location tracker ·
[transport](https://git.dev.devlogit.ru/itdevlog/transport) — Yekaterinburg transport PWA ·
[ServerBot](https://git.dev.devlogit.ru/itdevlog/ServerBot) — Debian VPS fleet manager over SSH ·
[manage](https://git.dev.devlogit.ru/itdevlog/manage) — reusable `manage.sh` for bot operations.

All public repositories: [git.dev.devlogit.ru/itdevlog](https://git.dev.devlogit.ru/itdevlog?tab=repositories).

---

## 📫 Связь

Вопросы, баги и предложения — через **Issues** в соответствующем репозитории на Gitea.
