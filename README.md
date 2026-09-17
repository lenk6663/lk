# Личный кабинет для клиентов компании
[Вся документация](https://se.cs.petrsu.ru/wiki/%D0%9B%D0%B8%D1%87%D0%BD%D1%8B%D0%B9_%D0%BA%D0%B0%D0%B1%D0%B8%D0%BD%D0%B5%D1%82_%D0%B4%D0%BB%D1%8F_%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%BE%D0%B2_%D0%BA%D0%BE%D0%BC%D0%BF%D0%B0%D0%BD%D0%B8%D0%B8)

## Требования

* Docker + Docker Compose
* Node.js 20+ для разработки

---

## Быстрый запуск (Docker)

1. **Очистка старых контейнеров и запуск**

```bash
docker compose down -v
docker compose up --build -d
```

2. **Открыть в браузере**

```
http://localhost:8080
```

---

## Проверка статуса

```bash
docker compose ps
```

Убедитесь, что все сервисы в статусе `Running` или `Exited` (для миграций допустимо).

---

## Остановка

```bash
docker compose down
```

Полная очистка (включая тома с данными):

```bash
docker compose down -v
```

---

## Что поднимается

- **PostgreSQL** (internal + external)
- **MinIO** (объектное хранилище)
- **Backend API** (Node.js)
- **Frontend** (Nginx)
- **Миграции БД** (запускаются один раз)

---

## Доступ к сервисам

- Веб-интерфейс: `http://localhost:8080`
- Backend API: `http://localhost:3000` (внутри контейнера)
- WebSocket: `ws://localhost:3000/ws`
- MinIO Console: `http://localhost:9001`

---

## Логи

Просмотр логов всех сервисов:

```bash
docker compose logs -f
```

Логи конкретного сервиса:

```bash
docker compose logs -f backend
docker compose logs -f frontend
```
