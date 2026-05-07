# Library API + JWT

REST API для бібліотеки з JWT-аутентифікацією.
Зроблено на Django + DRF + SimpleJWT.

## Технології
- Python 3.x
- Django 5.x
- Django REST Framework
- djangorestframework-simplejwt

## Запуск через Docker

1. **Налаштування середовища:**
   - Скопіюйте шаблон змінних оточення:
     ```bash
     cp .env.example .env
     ```
   - (У файлі `.env` переконайтеся, що `DATABASE_URL` налаштований на хост `db`) [cite: 49, 50].

2. **Збірка та запуск контейнерів:**
   ```bash
   docker-compose up --build

