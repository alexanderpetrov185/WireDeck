# WireDeck

Система обработки и публикации финансовых новостей с доставкой через Telegram-канал. Монорепозиторий с бэкендом на NestJS/Node.js, фронтендом админ-панели на Next.js и Docker-инфраструктурой.

## О проекте

WireDeck собирает финансовые новости из RSS-источников, пропускает их через пайплайн обработки — дедупликация, анализ с помощью ИИ, перевод, модерация — и публикует одобренные материалы в Telegram-канал. Админ-панель позволяет вручную запускать пайплайн, модерировать посты и настраивать уровни надёжности источников.

## Основные компоненты

| Компонент | Назначение |
|-----------|------------|
| apps/backend | NestJS/Node.js API: приём RSS, дедупликация, ИИ-обработка, перевод, модерация, публикация в Telegram. Очереди задач через BullMQ, метрики Prometheus, отслеживание ошибок в Sentry. |
| apps/frontend | Next.js админ-панель (App Router): дашборд, запуск пайплайна, модерация постов, очередь на проверку. |
| infra/docker | Docker Compose: PostgreSQL, Redis, бэкенд, фронтенд, стек мониторинга (Prometheus, Grafana, Loki). |

## Технологический стек

- Backend: NestJS, Node.js, TypeScript, BullMQ, PostgreSQL, Redis, Telegram Bot API
- Frontend: Next.js, React, TypeScript
- Инфраструктура: Docker, Docker Compose, PostgreSQL, Redis, Prometheus, Grafana, Loki, Sentry

## Архитектура

```
Sources (RSS) → Collectors → Ingestion + Deduplication (raw)
                                     → AI Processing (raw → processed)
                                     → Translation (processed → queued)
                                     → Moderation (queued → approved / rejected)
                                     → Publishing (approved → published → Telegram)
```

Каждый тик планировщика создаёт задачу в BullMQ с фиксированным jobId. Если предыдущий прогон ещё активен, новый тик пропускается — это предотвращает дублирование публикаций.

## Запуск

### С Docker Compose

```bash
cp .env.example .env
docker compose up -d
```

Бэкенд доступен на http://localhost:3000, фронтенд — на http://localhost:3001.

### Без Docker

```bash
cp .env.example .env
npm install
npm run dev
```

Переменные окружения настраиваются в файле .env (пример в .env.example): подключение к базе данных, Redis, порты, настройки модерации и интеграция с Telegram.

## Логи и мониторинг

- Логи бэкенда: docker compose logs -f backend
- Метрики Prometheus: http://localhost:9090
- Grafana: http://localhost:3002
- Ошибки отправляются в Sentry (при заданном SENTRY_DSN)