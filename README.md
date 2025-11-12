# Backend_FastAPI_Training
репозиторий содержит учебное задание AVB python
№ | Ссылка на проект | Описание | 
---|---|---|
1 | [Задача для разработчиков Python](https://github.com/viktor7386203-oss/Backend_FastAPI_Training/blob/c9886786543c9b86c4349fb6b56c3b7819673cc2/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B0%20Backend_FastAPI_Training.ipynb) | # URL Shortener Service FastAPI-сервис для сокращения URL с асинхронными возможностями. Позволяет создавать короткие ссылки, выполнять редиректы и работать с внешними API.## Основные возможности:- Сокращение длинных URL через POST /- Редирект на оригинальные URL через GET /{short_id} Асинхронные запросы к внешним API через GET /api/async-data- RESTful API с автоматической документацией## Быстрый старт:```bashpip install fastapi uvicorn aiohttpuvicorn main:app --host 127.0.0.1 --port 8080 --reloadСервис будет доступен на [http://127.0.0.1:8080 | 
