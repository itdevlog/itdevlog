# Привет 👋

Я **itdevlog** — разработчик, который делает **Telegram-ботов, Mini Apps и веб-сервисы**
на Python и доводит их до самостоятельного хостинга на своих серверах.

Фокус: асинхронный backend, интеграции с Telegram, FastAPI, небольшие Svelte/PWA-фронтенды
и аккуратная эксплуатация (systemd, Caddy, резервные копии) через скрипты.

---

## 🧭 Направления

| Область | Что делаю |
|---|---|
| 🤖 **Telegram-боты** | Асинхронные боты на `python-telegram-bot` и `aiogram`: уведомления, FSM, планировщики, админ-панели |
| 📱 **Mini Apps** | Веб-приложения внутри Telegram (`WebApp`): FastAPI + Svelte, проверка `initData`, PWA |
| 🌐 **Веб-сервисы** | REST API и публичные сайты на FastAPI, Svelte 5 + Vite, Web Push, edge-развёртывание |
| 🛠 **Эксплуатация** | Self-hosting на Debian: `manage.sh`, systemd, Caddy/HTTPS, SQLite, бэкапы и откаты |
| ☕ **Java** | Учебные и десктопные проекты (Java 8, JavaFX, Maven) |

---

## 📦 Проекты

### 🏫 raspisanie — расписание школы в Telegram
Telegram-бот и публичный PWA-сайт расписания с **автоматическими уведомлениями о заменах**.
Несколько школ, классы/учителя/кабинеты, напоминания, Mini App, Web Push и edge-развёртывание.
`Python 3.11` · `python-telegram-bot` · `FastAPI` · `Svelte 5` · `MIT`
→ [itdevlog/raspisanie](https://github.com/itdevlog/raspisanie)

### 🫁 peakflow — дневник пикфлоуметрии для семьи
Telegram-бот и Mini App для отслеживания пиковой скорости выдоха (ПСВ): графики, аналитика,
PDF-отчёт врачу, геймификация. Мульти-семейный, с самопропускной регистрацией.
`Python 3.11` · `aiogram` · `FastAPI` · `SQLite` · `MIT`
→ [itdevlog/peakflow](https://github.com/itdevlog/peakflow)

### 🗣 alice-opencode — навык Яндекс.Алисы с LLM
Навык для Яндекс.Алисы на FastAPI: ответы через OpenAI-совместимый API, погода,
память диалога и гибридная схема ответа под жёсткий лимит 4,5 с Алисы.
`Python 3.11` · `FastAPI` · `SQLite` · `MIT`
→ [itdevlog/alice-opencode](https://github.com/itdevlog/alice-opencode)

### 🖥 ServerBot — управление парком VPS из Telegram
Бот для мониторинга и администрирования Debian-серверов по SSH: метрики, сервисы,
обновления, Docker, алерты. Опасные действия — только с подтверждением и аудитом.
`Python` · `python-telegram-bot` · `SSH`
→ [itdevlog/ServerBot](https://github.com/itdevlog/ServerBot)

### ⚙️ manage — шаблон эксплуатации Telegram-бота
Один `manage.sh` для установки, обновления, бэкапов, диагностики и HTTPS: `install`,
`update`, `doctor`, `backup/restore`, `caddy`. Много инстансов на одном сервере.
`Bash` · `systemd` · `Caddy` · `MIT`
→ [itdevlog/manage](https://github.com/itdevlog/manage)

<details>
<summary>Другие репозитории</summary>

- **school** — JavaFX-приложение: проверка очерёдности в 1 класс по данным портала города (Java 8, Maven).
- **TelegramBotGame** — Telegram-бот с мини-играми и статистикой (Python).

</details>

---

## 🌐 English

I build **Telegram bots, Telegram Mini Apps and small web services** in Python — with an
emphasis on async backends, FastAPI, Svelte/PWA frontends, and clean self-hosting
(systemd, Caddy, SQLite, backups).

**Featured:** [raspisanie](https://github.com/itdevlog/raspisanie) — school schedule bot + PWA with
change alerts · [peakflow](https://github.com/itdevlog/peakflow) — PEF diary (bot + Mini App) ·
[alice-opencode](https://github.com/itdevlog/alice-opencode) — Yandex Alice skill on FastAPI ·
[ServerBot](https://github.com/itdevlog/ServerBot) — Debian VPS fleet manager over SSH ·
[manage](https://github.com/itdevlog/manage) — reusable `manage.sh` for bot operations.

---

## 📫 Связь

Вопросы, баги и предложения — через **Issues** в соответствующем репозитории.
