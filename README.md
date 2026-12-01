# WireDeck

AI-управляемая система обработки финансовых новостей с публикацией в Telegram-канал. онорепозиторий с бэкендом на NestJS/Node.js, фронтендом-админкой на Next.js и Docker-инфраструктурой.

## то делает проект

Система собирает финансовые новости из RSS-источников, пропускает их через пайплайн обработки (дедупликация, -анализ, перевод, модерация) и публикует одобренные материалы в Telegram-канал. дмин-панель позволяет вручную запускать пайплайн, модерировать посты и настраивать уровни надёжности источников.

## сновные компоненты

| омпонент | тветственность |
|-----------|-----------------|
| `apps/backend` | NestJS/Node.js API. риём RSS, дедупликация, -обработка, перевод, модерация, публикация в Telegram. BullMQ для очередей задач, Prometheus `/metrics` для мониторинга, Sentry для отслеживания ошибок. |
| `apps/frontend` | Next.js админ-панель (App Router). ашборд, ручной запуск пайплайна, модерация постов, просмотр очереди. |
| `infra/docker` | Docker Compose: PostgreSQL, Redis, бэкенд, фронтенд, стек мониторинга (Prometheus, Grafana, Loki). |

## Технологический стек

- **Backend:** NestJS, Node.js, TypeScript, BullMQ, PostgreSQL, Redis, Telegram Bot API
- **Frontend:** Next.js, React, TypeScript
- **нфраструктура:** Docker, Docker Compose, Prometheus, Grafana, Loki, Sentry
- **Языки:** TypeScript, JavaScript

## рхитектура высокого уровня

```
Sources (RSS) → Collectors → Ingestion + Deduplication (raw)
                                     → AI Processing (raw → processed)
                                     → Translation (processed → queued)
                                     → Moderation (queued → approved / rejected)
                                     → Publishing (approved → published → Telegram)
```

аждый тик планировщика создаёт BullMQ-задачу с фиксированным jobId. сли предыдущий прогон ещё активен — новый тик пропускается, что предотвращает дублирование публикаций.

## онфигурация и переменные окружения

Скопируйте `.env.example` в `.env` и заполните реальные значения перед запуском:

```bash
cp .env.example .env
```

лючевые переменные:

- `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` — подключение к PostgreSQL
- `REDIS_HOST`, `REDIS_PORT` — подключение к Redis для BullMQ
- `PORT` — порт бэкенда (по умолчанию 3000)
- `NODE_ENV` — режим работы (development/production)
- `SENTRY_DSN` — DSN для отслеживания ошибок в Sentry
- `MODERATION_MODE` — режим модерации: `auto`, `hybrid`, `manual`
- `MODERATION_AUTO_IMPORTANCE_MIN` — порог важности для автопубликации (0..1)
- `LOG_LEVEL` — уровень логирования (error, warn, info, http, verbose, debug, silly)

## становка и запуск

### С Docker Compose (рекомендуется)

```bash
cp .env.example .env
# отредактируйте .env, задав реальные пароли и настройки
docker compose up -d
```

экенд будет доступен на `http://localhost:3000`, фронтенд на `http://localhost:3001`.

### ез Docker

```bash
cp .env.example .env
npm install
npm run dev
```

## оги и мониторинг

- оги бэкенда: `docker compose logs -f backend`
- етрики Prometheus: `http://localhost:9090` (внутри Docker-сети)
- Grafana: `http://localhost:3002` (требует настройки в compose)
- шибки отправляются в Sentry (если задан `SENTRY_DSN`)

## странение неисправностей

| Симптом | озможная причина | ействие |
|---------|-------------------|----------|
| анал «молчит» | `MODERATION_MODE` не `auto`, или очередь модерации пуста | роверьте настройки в админке и переменные окружения |
| убли публикаций | роблема с BullMQ дедупликацией | бедитесь, что Redis доступен и jobId формируются корректно |
| шибки 503 от бэкенда | PostgreSQL или Redis недоступны | роверьте `docker compose logs postgres` и `docker compose logs redis` |
| осты не переводятся | `TRANSLATION_TARGET_LANGUAGE` или ключ  не заданы | роверьте `.env` и настройки -провайдера |

## звестные ограничения и статус

- Content Enrichment не реализован и не в roadmap
- Twitter/X коллектор выключен без `TWITTER_API_KEY` (нулевые расходы, никаких вызовов к вендору)
- ремиум-источники (WSJ, FT, Bloomberg) часто возвращают 403 или paywall
- Статус: активный проект, развивается спринтами

## езопасность

- айл `.env` не отслеживается в Git (добавлен в `.gitignore`)
- `.env.example` содержит только имена переменных без реальных значений
- `compliance.lists.json` и `twitter.watchlist.json` не попадают в репозиторий (только `.example` версии)
