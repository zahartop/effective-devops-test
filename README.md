# Тестовое задание Effective Mobile — DevOps

Python-бэкенд на стандартной библиотеке (`http.server`) за nginx-реверс-прокси, запущенные через Docker Compose. Nginx принимает запросы на порту 80 и проксирует их на бэкенд внутри изолированной Docker-сети. Порт 8080 бэкенда **не публикуется** на хост.

## Архитектура

```
Client
  │
  ▼ :80
nginx (nginx:1.27-alpine)
  │  proxy_pass
  ▼ :8080
backend (python:3.12-alpine)   ← только внутри app-net
```

## Требования

- Docker Engine ≥ 24
- Docker Compose v2 (плагин `docker compose`)

## Запуск

```bash
docker compose up -d --build
```

## Проверка

```bash
curl http://localhost
# Hello from Effective Mobile!
```

Ожидаемый HTTP-статус — `200 OK`, тело — строка без переноса строки в конце.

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
└── README.md
```
