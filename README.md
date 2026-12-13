# Guestbook

Гостевая книга на FastAPI с базой данных PostgreSQL.

## Что нужно
- Docker Desktop
- uv

## Запуск
1. Создать файл .env на основе .env.example.
2. Выполнить команду: docker compose up -d

Приложение: http://localhost:8000

## Настройки
Настройки указаны в .env.example.
Секреты хранятся в локальном файле .env.

## Эндпоинты
- GET / — приветствие
- GET /health — проверка работы
- GET /messages — список сообщений
- POST /messages — добавление сообщения
