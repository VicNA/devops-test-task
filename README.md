# Docker Nginx + Backend Test Task

## Описание

Проект разворачивает простое веб-приложение, доступное пользователю через nginx.
Nginx выступает в роли reverse proxy и проксирует запросы к backend-сервису.

## Архитектура

nginx → backend (Python HTTP server)

## Требования

- Docker
- Docker Compose

## Запуск проекта

Клонировать репозиторий:

```bash
git clone <repository_url>
cd <repository_name>
```

Собрать и запустить сервисы:

```bash
docker compose up --build
```

## Проверка работоспособности

После запуска выполнить команду:

```bash
curl http://localhost
```

Ожидаемый ответ:

```
Hello from Effective Mobile!
```

## Используемые технологии

- Docker
- Docker Compose
- Nginx
- Python (http.server)