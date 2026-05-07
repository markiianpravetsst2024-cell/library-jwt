# Library API + JWT

REST API для бібліотеки з JWT-аутентифікацією.
Зроблено на Django + DRF + SimpleJWT.

## Технології
- Python 3.x
- Django 5.x
- Django REST Framework
- djangorestframework-simplejwt

## Запуск
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

## Auth Endpoints
- POST /api/register/      — реєстрація
- POST /api/token/         — логін (отримати access+refresh)
- POST /api/token/refresh/ — оновити access

## CRUD Endpoints
- GET/POST       /api/authors/
- GET/PUT/DELETE /api/authors/{id}/
- GET/POST       /api/books/
- GET/PUT/DELETE /api/books/{id}/

GET для всіх — публічний. Решта — потребує JWT у заголовку:
Authorization: Bearer <access_token>