# Reverse Proxy с Nginx и Python‑бэкендом задание от Effective Mobile

Простое приложение с reverse‑proxy на базе Docker Compose: Nginx проксирует запросы на Python‑сервер.

**Как работает:**
1. Клиент отправляет запрос на `http://localhost`.
2. Nginx (слушает порт 80) получает запрос.
3. Nginx проксирует запрос на сервис `backend` (порт 8080 внутри сети Docker).
4. Backend возвращает ответ: `"Hello from Effective Mobile!"`.
5. Nginx передаёт ответ клиенту.

**Важные особенности:**
* Backend доступен только внутри Docker‑сети (порт не проброшен на хост).
* Nginx это единственная точка входа (проброшен порт 80).
* Приложение запускается не от root.
* Реализован healthcheck для бэкенда.

## Инструкция по запуску

### Шаг 1. Установите [Docker и Docker Compose](https://docs.docker.com/engine/install/)

### Шаг 2. Клонируйте данный репозиторий к себе локально на машину с Docker и перейдите в него
```
git clone https://github.com/solodium19/8d1a51b469-test.git
cd 8d1a51b469-test
```

### Шаг 3. Запускаем проект через Docker Compose. В папке с проектом запускаем команду:
```
docker-compose up --build -d
```
**Что происходит:**

* Docker Compose читает docker-compose.yml.

* Собирает образ бэкенда из backend/Dockerfile.

* Поднимает контейнеры backend и proxy(nginx:alpine) монтируя конфиг как постоянный том.

* Создаёт сеть webapp и подключает к ней оба контейнера.

* Пробрасывает порт 80 контейнера proxy на порт 80 хоста.

### Шаг 4. Проверка работоспособности нашего приложения. Ожидаемый результат: "Hello from Effective Mobile!"
```
curl http://localhost
```
### Если что-то не работает убедитесь, что команда docker-compose up --build -d выполнилась без ошибок, контейнеры находятся в статусе "Running" и порт 80 свободен на хосте.

