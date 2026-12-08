# Тестирование Reading Tracker API через Postman

Лабораторная работа №6. Подготовлена система тестирования REST API «Трекера чтения»: Postman Collection, Mock Server Examples, Environment и автоматические JavaScript-тесты.

## 1. Mock Server

Postman Cloud Mock Server (реально развёрнут из коллекции Reading Tracker API):

```text
https://76844f33-1574-474f-ab4e-7e55fdafd0f1.mock.pstmn.io
```

Сервер проверен напрямую через Newman: **20 запросов, 84 assertions, 0 ошибок**.

Для локального запуска используется `http://127.0.0.1:3000`. API является mock-контрактом будущего backend и не заявляется как подключённый к текущему `localStorage`-прототипу.

## 2. Артефакты в репозитории

- [Postman Collection v2.1](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/postman/Reading_Tracker_API.postman_collection.json) — 20 запросов и 32 Examples;
- [Postman Cloud Environment](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/postman/Reading_Tracker_Postman_Mock.postman_environment.json);
- [Local Environment](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/postman/Reading_Tracker_Local.postman_environment.json);
- [Полная документация API](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/docs/api/README.md);
- [Локальный mock server](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/api/mock-server.js);
- [Newman test runner](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/api/run-tests.js).

## 3. Endpoints

### Authentication

- `POST /auth/login` — авторизация, возврат тестового токена и `user_id`.

### Books Management

- `GET /books` — список книг, поиск, фильтр по статусу и сортировка;
- `POST /books` — создание книги;
- `GET /books/:id` — получение книги;
- `PATCH /books/:id` — изменение статуса и прогресса;
- `DELETE /books/:id` — удаление книги.

### Reviews

- `PUT /books/:id/review` — создание или обновление рецензии;
- `GET /books/:id/review` — получение рецензии;
- `DELETE /books/:id/review` — удаление рецензии.

## 4. Сценарии и Examples

Коллекция разделена на папки **Authentication**, **Books Management** и **Reviews**. Подготовлены успешные и ошибочные ответы:

- `200 OK` — чтение, обновление и удаление;
- `201 Created` — создание книги;
- `400 Bad Request` — ошибки названия, автора, страниц, рецензии или оценки;
- `401 Unauthorized` — неверные учётные данные;
- `404 Not Found` — отсутствующая книга или рецензия;
- `409 Conflict` — книга с таким названием уже существует.

Для запросов с JSON включён `x-mock-match-request-body: true`, чтобы Postman Mock выбирал Example с учётом тела запроса.

## 5. Environment и цепочки запросов

- `Login` сохраняет `auth_token` и `user_id`;
- `Get All Books` сохраняет `book_id`;
- `Create Book` сохраняет `created_book_id`;
- `Get Created Book` использует сохранённый ID и проверяет созданную книгу.

## 6. Автоматическая проверка

JavaScript-тесты проверяют статусы, Content-Type, время ответа, структуру JSON, диапазоны значений, коды ошибок и расчёт процента.

Результат локального Newman-прогона: **20 запросов, 84 assertions, 0 ошибок**.

```bash
npm ci
npm run test:api
```

Для ручной работы с локальным mock:

```bash
npm run mock
```

Затем нужно выбрать Environment `Reading Tracker Local` и запустить коллекцию через Collection Runner.
