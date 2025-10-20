Отлично! Если ты используешь PostgreSQL в Docker и у тебя есть `.bak`-файл (в **бинарном формате**, созданный через `pg_dump -Fc`), то его можно восстановить с помощью `pg_restore` **внутри или через контейнер**.

Вот подробная инструкция 👇

---

## ✅ Шаг 0: Предпосылки

Предположим:

- Твой `.bak`-файл: `my_backup.bak`
    
- Контейнер PostgreSQL уже работает
    
- Имя контейнера: `pg_container`
    
- Пользователь PostgreSQL: `postgres`
    
- Ты хочешь восстановить в БД: `mydb`
    

---

## 🧱 Шаг 1: Копируем `.bak` в контейнер

```bash
docker cp my_backup.bak pg_container:/tmp/my_backup.bak
```

---

## 🛠️ Шаг 2: Создаём базу в контейнере (если её ещё нет)

```bash
docker exec -u postgres pg_container createdb mydb
```

---

## 🗂️ Шаг 3: Восстанавливаем `.bak` в базу через `pg_restore`

```bash
docker exec -u postgres pg_container pg_restore -d mydb /tmp/my_backup.bak
```

Если нужна поддержка ролей, схем, данных и т. д., можешь добавить флаги:

```bash
docker exec -u postgres pg_container pg_restore \
  -d mydb \
  --verbose \
  --clean \
  --create \
  /tmp/my_backup.bak
```

> ⚠️ Если используешь `--create`, то база будет создаваться из дампа, и тебе не нужно создавать её вручную (в этом случае восстанавливай в `postgres` или другую временную БД).

---

## 🧪 Шаг 4: Проверка в DBeaver

После восстановления:

1. Подключись к контейнеру PostgreSQL через DBeaver (используя порт, например, `localhost:5432`)
    
2. Убедись, что база `mydb` есть и в ней есть нужные таблицы/данные
    

---

## ✅ Альтернативный путь: использование `pg_restore` **из хоста**

Если ты не хочешь заходить внутрь контейнера, но у тебя есть `pg_restore` локально, можно подключиться к контейнеру по порту (если он проброшен):

```bash
pg_restore -h localhost -p 5432 -U postgres -d mydb my_backup.bak
```

Перед этим:

- Убедись, что PostgreSQL контейнер проброшен на порт хоста (например, `5432:5432`)
    
- Убедись, что ты знаешь пароль пользователя `postgres`
    

---

## 📦 Пример docker-compose (на всякий случай)

```yaml
version: '3.8'
services:
  db:
    image: postgres:16
    container_name: pg_container
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data

volumes:
  pg_data:
```

---

## 📌 Вывод

|Шаг|Команда|
|---|---|
|Скопировать `.bak`|`docker cp my_backup.bak pg_container:/tmp/`|
|Создать базу|`docker exec -u postgres pg_container createdb mydb`|
|Восстановить|`docker exec -u postgres pg_container pg_restore -d mydb /tmp/my_backup.bak`|

---

Если хочешь, я могу помочь написать скрипт, который автоматизирует все эти шаги.