## Запуск

```bash
docker compose up -d --build
```

## Проверка

```bash
curl http://localhost
# Hello from Effective Mobile!
```

## Как работает

```
клиент
  │
  :80
nginx (nginx:1.27-alpine)
  │
  backend:8080 (внутренняя сеть app-net)
backend (python:3.12-alpine)
```

Nginx принимает входящие запросы на порту 80 и проксирует их на сервис backend по имени контейнера внутри bridge-сети `app-net`. Backend не публикует порты наружу и доступен только через nginx.

## Использованы

- Python 3.12-alpine: backend, `http.server` из стандартной библиотеки
- nginx 1.27-alpine: reverse proxy
- Docker Compose: оркестрация контейнеров