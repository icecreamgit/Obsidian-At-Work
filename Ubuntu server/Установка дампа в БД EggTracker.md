Отлично — если `file` показывает **“PostgreSQL custom database dump”**, значит это дамп формата **pg_dump -Fc** (тот самый “правильный”). Ниже — пошагово, как накатить его в базу **EggTracker** на Ubuntu 24.04.

> ⚠️ Про имя БД: в Postgres имена без кавычек приводятся к нижнему регистру. Если вы создадите `"EggTracker"` c заглавными, её всегда придётся писать в кавычках. Проще назвать `eggtracker`. Я покажу оба варианта.

---

# 0) Подготовка и резервная копия (на всякий)

```bash
# убедиться что PostgreSQL стоит и запущен
sudo apt update
sudo apt install -y postgresql
sudo systemctl enable --now postgresql

# если БД уже существовала — сделаем её резервную копию (опционально)
sudo -u postgres pg_dump -Fc "dbname=EggTracker" -f /tmp/EggTracker.before.$(date +%F).dump 2>/dev/null || true
```

# 1) Посмотреть состав дампа

```bash
sudo -u postgres pg_restore -l /tmp/egg-tracker-chik-22-09-2025.bak | head -n 40
```

Если в списке видите строку вида `DATABASE - EggTracker` — дамп был сделан с опцией `-C` (включает `CREATE DATABASE`). Тогда удобнее восстановить с `--create`. Если строки БД нет — просто восстановим в заранее созданную базу.

---

# Вариант A — дамп **содержит CREATE DATABASE** (был сделан с `-C`)

Это самый чистый способ.

```bash
# На всякий: если БД существует — удалим (FORCE доступен в PG 13+)
sudo -u postgres psql -c 'DROP DATABASE IF EXISTS "EggTracker" WITH (FORCE);'

# Восстанавливаем: подключаемся к postgres, а дамп сам создаст БД
sudo -u postgres pg_restore \
  --create \
  --no-owner --no-privileges \
  --role=postgres \
  --jobs=$(nproc) \
  --dbname=postgres \
  /tmp/egg-tracker-chik-22-09-2025.bak
```

# Вариант B — дамп **НЕ содержит CREATE DATABASE**

Создадим БД и накатим в неё.

**Вариант с Заглавными (строго "EggTracker"):**

```bash
sudo -u postgres psql -c 'DROP DATABASE IF EXISTS "EggTracker" WITH (FORCE);'
sudo -u postgres psql -c 'CREATE DATABASE "EggTracker" OWNER postgres TEMPLATE template0 ENCODING "UTF8";'

sudo -u postgres pg_restore \
  --no-owner --no-privileges \
  --role=postgres \
  --jobs=$(nproc) \
  --dbname="EggTracker" \
  /tmp/egg-tracker-chik-22-09-2025.bak
```

**Рекомендованный вариант (нижний регистр):**

```bash
sudo -u postgres psql -c 'DROP DATABASE IF EXISTS eggtracker WITH (FORCE);'
sudo -u postgres psql -c "CREATE DATABASE eggtracker OWNER postgres TEMPLATE template0 ENCODING 'UTF8';"

sudo -u postgres pg_restore \
  --no-owner --no-privileges \
  --role=postgres \
  --jobs=$(nproc) \
  --dbname=eggtracker \
  /tmp/egg-tracker-chik-22-09-2025.bak
```

---

# 2) Частые нюансы и решения

- **Роли/владельцы в дампе.** Ключи `--no-owner --no-privileges` позволяют не требовать существования старых ролей — все объекты станет владеть `--role=postgres` (или подставьте нужную роль). После восстановления можно переоформить:
    
    ```bash
    sudo -u postgres psql -d "EggTracker" -c "ALTER SCHEMA public OWNER TO postgres;"
    # или массово:
    sudo -u postgres psql -d "EggTracker" -c "REASSIGN OWNED BY postgres TO postgres;"
    ```
    
- **Расширения.** Если дамп ссылается на расширения (например, `uuid-ossp`, `postgis`), установите пакеты и создайте их:
    
    ```bash
    # пример:
    sudo apt install -y postgresql-contrib
    sudo -u postgres psql -d "EggTracker" -c "CREATE EXTENSION IF NOT EXISTS \"uuid-ossp\";"
    ```
    
    Если при `pg_restore` увидите ошибки “extension does not exist” — сообщите имя, скажу какой пакет поставить.
    
- **Совместимость версий.** Обычно `pg_restore` позволяет восстановить дамп в такую же или более новую мажорную версию PG. Если дамп очень старый/специфичный — пришлите первую строку `pg_restore -l`, проверим.
    

---

# 3) Проверка результата

```bash
# список баз и владелец
sudo -u postgres psql -c '\l+'

# таблички и схемы внутри БД
sudo -u postgres psql -d "EggTracker" -c '\dn'
sudo -u postgres psql -d "EggTracker" -c '\dt *.*'

# тестовое подключение по TCP (если нужен порт, пароль и т.п.)
PGPASSWORD='lqaz' psql "host=localhost port=5432 dbname=EggTracker user=postgres" -c "select current_database(), current_user, inet_server_port();"
```

