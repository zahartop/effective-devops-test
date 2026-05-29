# Тестовое задание Effective Mobile — DevOps

## Назначение

Минимальный стек для проверки навыков Docker и nginx: Python-бэкенд на `http.server` и reverse proxy nginx в двух контейнерах. Снаружи доступен только порт 80; бэкенд слушает 8080 только внутри Docker-сети `app-net`.

## Архитектура

```
Client → host:80 → nginx:80 → backend:8080 (docker network only)
```

## Требования

- Docker Engine ≥ 24
- Docker Compose v2 (плагин `docker compose`)

## Быстрый старт

```bash
docker compose up -d --build
docker compose ps
docker compose exec nginx nginx -t
curl http://localhost
```

Ожидаемый ответ `curl` — ровно строка без перевода строки в конце:

```text
Hello from Effective Mobile!
```

Проверка, что backend не доступен с хоста напрямую:

```bash
curl http://localhost:8080
# ожидается ошибка подключения
```

## Остановка

```bash
docker compose down
```

## Структура проекта

```
├── backend/
│   ├── app.py          # HTTP-сервер на порту 8080 (stdlib)
│   └── Dockerfile      # python:3.12-alpine, non-root appuser
├── nginx/
│   ├── nginx.conf      # Полный конфиг nginx с upstream backend
│   └── conf.d/
│       └── 99-empty.conf  # Заглушка: не даёт загрузить stock default.conf
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```
