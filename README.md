# Library REST API

Простое REST API для управления книгами.

## Технологии

- Python
- Flask
- Docker

## Endpoints

GET /books – получить список книг  
GET /books/{id} – получить книгу по id  
POST /books – добавить книгу  

## Сборка Docker образа

docker build -t library-api .

## Запуск контейнера

docker run -p 5000:5000 library-api

## Примеры запросов

Получить список книг:

curl http://localhost:5000/books

Добавить книгу:

curl -X POST http://localhost:5000/books \
-H "Content-Type: application/json" \
-d '{"title":"Dune","author":"Frank Herbert"}'