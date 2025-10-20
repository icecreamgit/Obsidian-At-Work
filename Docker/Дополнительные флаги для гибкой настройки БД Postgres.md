
## 🔹 Дополнительные полезные опции (на будущее)

Можно расширить команду, добавив:

### 1. Указать имя базы данных
```bash
-e POSTGRES_DB=myapp_db
```
Создаст базу `myapp_db` вместо стандартной `postgres`.

### 2. Указать имя пользователя
```bash
-e POSTGRES_USER=myuser
```
Создаст пользователя `myuser` (вместо `postgres`).

### 3. Проброс портов
```bash
-p 5432:5432
```
Открывает порт 5432 контейнера на порт 5432 хоста (по умолчанию PostgreSQL слушает 5432).

### 4. Сохранение данных (volume)
```bash
-v pgdata:/var/lib/postgresql/data
```
Сохраняет данные БД между перезапусками контейнера.

---

## ✅ Пример улучшенной команды

```bash
docker run --name my-postgres \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=strongpassword123 \
  -e POSTGRES_DB=myapp_db \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  -d postgres
```

Теперь:
- Пользователь: `admin`
- Пароль: `strongpassword123`
- База: `myapp_db`
- Доступна по `localhost:5432`
- Данные сохраняются
